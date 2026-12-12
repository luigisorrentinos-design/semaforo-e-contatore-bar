/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/
*/
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// Dimensioni standard OLED 0.96" (128x64 pixel)
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

// Inizializza il display OLED
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

#define IR_SENSOR_ENTRATA 1
#define IR_SENSOR_USCITA 5

#define LED_VERDE 4
#define LED_GIALLO 3
#define LED_ROSSO 2

const int Limite_giallo = 8;
const int Limite_rosso = 12;

int personepresenti = 0;

int statoIngressoAttuale = LOW;
int statoIngressoPrecedente = LOW;

int statoUscitaAttuale = LOW;
int statoUscitaPrecedente = LOW;

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_GIALLO, OUTPUT);
  pinMode(LED_ROSSO, OUTPUT);

  pinMode(IR_SENSOR_ENTRATA, INPUT);
  pinMode(IR_SENSOR_USCITA, INPUT);

  // Avvio display OLED (indirizzo standard 0x3D)
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3D)) {
    Serial.println("Display OLED non trovato!");
    for (;;); // Blocca se non trova lo schermo
  }

  display.setTextColor(SSD1306_WHITE);
  aggiornaDisplay();

}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int statoIngressoAttuale = digitalRead(IR_SENSOR_ENTRATA);
  if (statoIngressoAttuale == LOW && statoIngressoPrecedente == HIGH) {
    personepresenti++;
    aggiornaDisplay();
    delay(500); // Piccola pausa anti-rimbalzo per evitare doppi conteggi
 }
  statoIngressoPrecedente = statoIngressoAttuale;

  // 2. CONTROLLO SENSORE USCITA
  statoUscitaAttuale = digitalRead(IR_SENSOR_USCITA);

  if (statoUscitaAttuale == LOW & statoUscitaPrecedente == HIGH) {
    if (personepresenti > 0) {
      personepresenti--;
    }
    aggiornaDisplay();
    delay(500);
  }
   statoUscitaPrecedente = statoUscitaAttuale;

   if (personepresenti >= Limite_rosso ) {
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_GIALLO, LOW);
    digitalWrite(LED_ROSSO, HIGH);
   }
   else if (personepresenti >= Limite_giallo ) {
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_GIALLO, HIGH);
    digitalWrite(LED_ROSSO, LOW);
  }
  else {
    // Sotto entrambe le soglie -> VERDE
    digitalWrite(LED_VERDE, HIGH);
    digitalWrite(LED_GIALLO, LOW);
    digitalWrite(LED_ROSSO, LOW);
  }
}
 
void aggiornaDisplay() {
  display.clearDisplay();
  
  // Titolo in alto
  display.setTextSize(1);
  display.setCursor(15, 5);
  display.println("PERSONE PRESENTI:");

  // Numero grande al centro
  display.setTextSize(4);
  display.setCursor(45, 25);
  display.println(personepresenti);

  display.display(); // Comando obbligatorio per mostrare le modifiche sull'OLED
}
