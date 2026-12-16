*
  Medidor de pH y TDS con ESP32, LCD 20x4 I2C
  y control de válvulas con dos servomotores (GPIO 17 y GPIO 16).
  Librerías requeridas: Wire.h, LiquidCrystal_I2C.h y ESP32Servo.h
*/

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <ESP32Servo.h>
#include <math.h>

// Pines I2C por defecto en ESP32
#define SDA_PIN 13
#define SCL_PIN 14

// Pines ADC1 recomendados (solo entrada analógica)
#define PH_PIN  12
#define TDS_PIN 5

// Pines PWM para servomotores de válvulas
#define SERVO_POTABLE_PIN     2
#define SERVO_NO_POTABLE_PIN  4

// Pin para pulso de 20 ms al detectar agua potable
#define POTABLE_SIGNAL_PIN 27
const unsigned long POTABLE_PULSE_MS = 20;

// Posición cerrada (neutra) y giro de 35° desde 90°
// Si en tu montaje "izquierda" y "derecha" salen invertidos, intercambia 55 y 125
const int SERVO_CLOSED_ANGLE     = 90;
const int POTABLE_OPEN_ANGLE     = 55;   // 90° - 35°
const int NO_POTABLE_OPEN_ANGLE  = 125;  // 90° + 35°

// Tiempos de operación (ms)
const unsigned long WAIT_BEFORE_VALVE_MS = 10000; // 10 s tras detectar agua antes de actuar
const unsigned long VALVE_OPEN_MS        = 4000;  // Tiempo que permanece abierta la válvula
const unsigned long POST_CLOSE_MS        = 1000;  // Pausa tras cerrar antes de volver a evaluar

// Umbrales mínimos para detectar que hay suficiente agua en el recipiente
// Ajusta según las lecturas en seco vs. con agua de tu sensor TDS
const int   MIN_TDS_RAW_WATER  = 80;
const float MIN_TDS_VOLT_WATER = 0.06;

// Parámetros ADC del ESP32 (12 bits -> 0 a 4095)
const float ADC_MAX = 4095.0;
const float V_REF = 3.3;

// Configuración específica para sensor TDS en ESP32
const float TDS_VREF_PIN = 3.3;
const float TDS_SENSOR_SCALE = 1.0;
float tds_k_value = 1.0;
float water_temp_c = 25.0;

// Umbrales configurables de referencia para pH y TDS (estimación parcial)
const float PH_MIN_POTABLE = 6.5;
const float PH_MAX_POTABLE = 8.5;
const float TDS_MAX_POTABLE_PPM = 500.0;

// LCD 20x4 I2C (dirección habitual: 0x27 o 0x3F)
LiquidCrystal_I2C lcd(0x27, 20, 4);

// Objetos Servo
Servo servoPotable;
Servo servoNoPotable;

// Calibración de pH (ajustar tras calibrar con soluciones buffer)
float calibration_value = 21.34;
float slope = -5.70;

int buffer_arr[10];

void lcdPrintLine(uint8_t row, const char* text) {
  lcd.setCursor(0, row);
  char buf[21];
  snprintf(buf, sizeof(buf), "%-20s", text);
  lcd.print(buf);
}

void moveServoSmooth(Servo &servo, int fromAngle, int toAngle, int stepDelayMs = 12) {
  if (fromAngle < toAngle) {
    for (int pos = fromAngle; pos <= toAngle; pos++) {
      servo.write(pos);
      delay(stepDelayMs);
    }
  } else {
    for (int pos = fromAngle; pos >= toAngle; pos--) {
      servo.write(pos);
      delay(stepDelayMs);
    }
  }
}

void emitirPulsoPotable() {
  digitalWrite(POTABLE_SIGNAL_PIN, HIGH);
  delay(POTABLE_PULSE_MS);
  digitalWrite(POTABLE_SIGNAL_PIN, LOW);
}

float readFilteredPH(float* outVolt = nullptr) {
  for (int i = 0; i < 10; i++) {
    buffer_arr[i] = analogRead(PH_PIN);
    delay(20);
  }

  for (int i = 0; i < 9; i++) {
    for (int j = i + 1; j < 10; j++) {
      if (buffer_arr[i] > buffer_arr[j]) {
        int temp = buffer_arr[i];
        buffer_arr[i] = buffer_arr[j];
        buffer_arr[j] = temp;
      }
    }
  }

  unsigned long avgval = 0;
  for (int i = 2; i < 8; i++) {
    avgval += buffer_arr[i];
  }

  float volt = ((float)avgval * V_REF / ADC_MAX) / 6.0;
  if (outVolt != nullptr) {
    *outVolt = volt;
  }
  return slope * volt + calibration_value;
}

float readTDS_ESP32(float* outPinVolt = nullptr, float* outEc_uScm = nullptr, int* outRaw = nullptr) {
  const int samples = 20;
  long sum = 0;

  for (int i = 0; i < samples; i++) {
    sum += analogRead(TDS_PIN);
    delay(8);
  }

  float rawAvg = (float)sum / samples;
  float pinVolt = (rawAvg * TDS_VREF_PIN) / ADC_MAX;
  float vSensor = pinVolt * TDS_SENSOR_SCALE;
  float vComp = vSensor / (1.0 + 0.02 * (water_temp_c - 25.0));

  float ec_mScm = (133.42 * pow(vComp, 3)
                   - 255.86 * pow(vComp, 2)
                   + 857.39 * vComp) * 0.001;

  if (ec_mScm < 0.0) {
    ec_mScm = 0.0;
  }

  float ec_uScm = ec_mScm * 1000.0 * tds_k_value;
  float tds_ppm = ec_uScm * 0.5;

  if (outPinVolt != nullptr) *outPinVolt = pinVolt;
  if (outEc_uScm != nullptr) *outEc_uScm = ec_uScm;
  if (outRaw != nullptr) *outRaw = (int)round(rawAvg);

  return tds_ppm;
}

bool hayAguaSuficiente(int tdsRaw, float tdsPinVolt, float phAct) {
  bool tdsDetectaAgua = (tdsRaw >= MIN_TDS_RAW_WATER) && (tdsPinVolt >= MIN_TDS_VOLT_WATER);
  bool phValido = (phAct >= 0.0) && (phAct <= 14.0);
  return tdsDetectaAgua && phValido;
}

bool esPotablePreliminar(float ph, float tds_ppm, const char** motivo) {
  bool phOk = (ph >= PH_MIN_POTABLE) && (ph <= PH_MAX_POTABLE);
  bool tdsOk = (tds_ppm <= TDS_MAX_POTABLE_PPM);

  if (phOk && tdsOk) {
    *motivo = "pH y TDS en rango";
    return true;
  }

  if (!phOk && !tdsOk) {
    *motivo = "pH y TDS fuera";
  } else if (!phOk) {
    *motivo = (ph < PH_MIN_POTABLE) ? "pH muy bajo" : "pH muy alto";
  } else {
    *motivo = "TDS alto";
  }
  return false;
}

void operarValvula(bool potable) {
  Servo &valvulaActiva = potable ? servoPotable : servoNoPotable;
  int targetOpenAngle = potable ? POTABLE_OPEN_ANGLE : NO_POTABLE_OPEN_ANGLE;
  const char* etiqueta = potable ? "VALVULA POTABLE" : "VALVULA NO POTABLE";

  Serial.print("Accionando ");
  Serial.print(etiqueta);
  Serial.print(" -> ABRIENDO a ");
  Serial.print(targetOpenAngle);
  Serial.println(" deg");

  lcdPrintLine(3, potable ? "Abriendo POTABLE..." : "Abriendo NO POTAB...");
  moveServoSmooth(valvulaActiva, SERVO_CLOSED_ANGLE, targetOpenAngle);

  lcdPrintLine(3, potable ? "Paso POTABLE activo" : "Paso NO POTAB activo");
  delay(VALVE_OPEN_MS);

  Serial.print("Cerrando ");
  Serial.print(etiqueta);
  Serial.println(" -> 90 deg");
  lcdPrintLine(3, "Cerrando a 90 deg...");
  moveServoSmooth(valvulaActiva, targetOpenAngle, SERVO_CLOSED_ANGLE);

  delay(POST_CLOSE_MS);
}

void mostrarLecturasEnLCD(float ph_act, float tds_ppm, const char* estadoStr, const char* linea4) {
  char phStr[8];
  char tdsStr[10];
  char line0[21];
  char line1[21];
  char line2[21];

  dtostrf(ph_act, 5, 2, phStr);
  dtostrf(tds_ppm, 6, 0, tdsStr);

  snprintf(line0, sizeof(line0), "=== %s ===", estadoStr);
  snprintf(line1, sizeof(line1), "pH:  %s", phStr);
  snprintf(line2, sizeof(line2), "TDS: %s ppm", tdsStr);

  lcdPrintLine(0, line0);
  lcdPrintLine(1, line1);
  lcdPrintLine(2, line2);
  lcdPrintLine(3, linea4);
}

void setup() {
  Serial.begin(115200);

  pinMode(POTABLE_SIGNAL_PIN, OUTPUT);
  digitalWrite(POTABLE_SIGNAL_PIN, LOW);

  analogReadResolution(12);
  analogSetPinAttenuation(PH_PIN, ADC_11db);
  analogSetPinAttenuation(TDS_PIN, ADC_11db);

  // Configuración PWM para servos en ESP32 (50 Hz estándar)
  servoPotable.setPeriodHertz(50);
  servoNoPotable.setPeriodHertz(50);
  servoPotable.attach(SERVO_POTABLE_PIN, 500, 2400);
  servoNoPotable.attach(SERVO_NO_POTABLE_PIN, 500, 2400);

  // Inician cerradas en 90 grados
  servoPotable.write(SERVO_CLOSED_ANGLE);
  servoNoPotable.write(SERVO_CLOSED_ANGLE);

  Wire.begin(SDA_PIN, SCL_PIN);
  lcd.init();
  lcd.backlight();

  lcdPrintLine(0, "Sistema de Monitoreo");
  lcdPrintLine(1, "pH + TDS + Valvulas");
  lcdPrintLine(2, "Valvulas en 90 deg");
  lcdPrintLine(3, "Esperando llenado...");
  delay(2000);
}

void loop() {
  servoPotable.write(SERVO_CLOSED_ANGLE);
  servoNoPotable.write(SERVO_CLOSED_ANGLE);
  digitalWrite(POTABLE_SIGNAL_PIN, LOW);

  float phVolt = 0.0;
  float ph_act = readFilteredPH(&phVolt);

  float tdsPinVolt = 0.0;
  float ec_uScm = 0.0;
  int tdsRaw = 0;
  float tds_ppm = readTDS_ESP32(&tdsPinVolt, &ec_uScm, &tdsRaw);

  bool aguaLista = hayAguaSuficiente(tdsRaw, tdsPinVolt, ph_act);

  if (!aguaLista) {
    Serial.print("Sin agua suficiente | TDS Raw: ");
    Serial.print(tdsRaw);
    Serial.print(" | V_TDS: ");
    Serial.print(tdsPinVolt, 3);
    Serial.print(" V | pH: ");
    Serial.println(ph_act, 2);

    mostrarLecturasEnLCD(ph_act, tds_ppm, "ESPERA AGUA", "Llenando camara...");
    delay(500);
    return;
  }

  // Agua detectada: esperar 10 segundos antes de decidir y abrir compuerta
  unsigned long inicioEspera = millis();
  while (millis() - inicioEspera < WAIT_BEFORE_VALVE_MS) {
    unsigned long restanteSeg = (WAIT_BEFORE_VALVE_MS - (millis() - inicioEspera) + 999) / 1000;

    ph_act = readFilteredPH(&phVolt);
    tds_ppm = readTDS_ESP32(&tdsPinVolt, &ec_uScm, &tdsRaw);

    if (!hayAguaSuficiente(tdsRaw, tdsPinVolt, ph_act)) {
      Serial.println("Nivel bajo durante espera; reiniciando conteo.");
      mostrarLecturasEnLCD(ph_act, tds_ppm, "ESPERA AGUA", "Nivel insuficiente");
      return;
    }

    char esperaMsg[21];
    snprintf(esperaMsg, sizeof(esperaMsg), "Actua en %lus...", restanteSeg);
    mostrarLecturasEnLCD(ph_act, tds_ppm, "ESTABILIZANDO", esperaMsg);

    Serial.print("Estabilizando (");
    Serial.print(restanteSeg);
    Serial.print("s) | pH: ");
    Serial.print(ph_act, 2);
    Serial.print(" | TDS: ");
    Serial.print(tds_ppm, 0);
    Serial.println(" ppm");
  }

  // Lectura final tras los 10 segundos
  ph_act = readFilteredPH(&phVolt);
  tds_ppm = readTDS_ESP32(&tdsPinVolt, &ec_uScm, &tdsRaw);

  if (!hayAguaSuficiente(tdsRaw, tdsPinVolt, ph_act)) {
    mostrarLecturasEnLCD(ph_act, tds_ppm, "ESPERA AGUA", "Sin agua al medir");
    return;
  }

  const char* motivo = "";
  bool potable = esPotablePreliminar(ph_act, tds_ppm, &motivo);

  if (potable) {
    emitirPulsoPotable();
  }

  Serial.print("RESULTADO FINAL -> pH: ");
  Serial.print(ph_act, 2);
  Serial.print(" | TDS: ");
  Serial.print(tds_ppm, 0);
  Serial.print(" ppm | Estado: ");
  Serial.print(potable ? "POTABLE*" : "NO POTABLE");
  Serial.print(" | ");
  Serial.println(motivo);

  mostrarLecturasEnLCD(ph_act, tds_ppm, potable ? "POTABLE*" : "NO POTABLE", motivo);
  delay(1000);

  operarValvula(potable);
}
