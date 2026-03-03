#include <BluetoothSerial.h>
#include <cstring>
#define A 18
#define B 19
#define C 5
#define D 15
#define E 2
#define F 21
#define G 13
#define DP 4
#define DIGIT1 22
#define DIGIT2 23
#define MAX_TIME 10
const int LED1 = 0;
const int LED2 = 16;
const int LED3 = 17;
BluetoothSerial ESP_BT;
String incoming;
unsigned long timp = millis();
int digitCurent;
void setup()
{
    pinMode(A, OUTPUT);      // A
    pinMode(B, OUTPUT);      // B
    pinMode(C, OUTPUT);      // C
    pinMode(D, OUTPUT);      // D
    pinMode(E, OUTPUT);      // E
    pinMode(F, OUTPUT);      // F
    pinMode(G, OUTPUT);      // G
    pinMode(DP, OUTPUT);     // DP
    pinMode(DIGIT1, OUTPUT); // DIGIT1
    pinMode(DIGIT2, OUTPUT); // DIGIT2

    Serial.begin(115200);

    pinMode(LED1, OUTPUT);
    pinMode(LED2, OUTPUT);
    ESP_BT.begin("axiiiii");
    Serial.println("Bluetooth Device is Ready to Pair");

    ledcSetup(0, 5000, 8);
    ledcAttachPin(2, 0);
    Serial.begin(115200);
}

void loop()
{
    if (ESP_BT.available())
    {
        char functie = ESP_BT.read();
        Serial.print("Received:");
        Serial.println(functie); // folosim pt a reusi sa citeasca separat comenzile de "LED1 ON", "LED2 ON", "ON", respectiv "OFF"
        if (functie != '\n')
        {
            incoming += functie;
        }
        else
        {
            incoming.trim();
            if (incoming.equals("VERDE"))
            {
                digitalWrite(LED1, LOW);
                digitalWrite(LED2, HIGH);
                ESP_BT.println("S a facut verde,puteti traversa strada!"); // apare culoarea verde

               aprindeCifra();

                delay(2000);
                digitalWrite(LED3, HIGH);
                delay(1500);
                digitalWrite(LED3, LOW);
                delay(1900);
                digitalWrite(LED3, HIGH);
                delay(1500);
                digitalWrite(LED3, LOW);
                delay(1800);
                digitalWrite(LED3, HIGH);
                delay(1500);
                digitalWrite(LED3, LOW);
                delay(1700);
                digitalWrite(LED3, HIGH);
                delay(1500);
                digitalWrite(LED3, LOW);
                delay(1600);
                digitalWrite(LED3, HIGH);
                delay(1500);
                digitalWrite(LED3, LOW);
                delay(1500);
                digitalWrite(LED3, HIGH);
                delay(1500);
                digitalWrite(LED3, LOW);

                digitalWrite(LED2, HIGH);
                digitalWrite(LED1, HIGH);
                ESP_BT.println("LED-urile 1 si 2 sunt  aprinse"); // apare culoarea galben
            }
        }
    }
}

 void aprindeCifra()
                {
                    digitalWrite(DIGIT1, LOW);  // DIGIT1
                    digitalWrite(DIGIT2, HIGH); // DIGIT2
                    digitalWrite(A, HIGH);      // a
                    digitalWrite(B, LOW);       // b
                    digitalWrite(C, HIGH);      // c
                    digitalWrite(D, HIGH);      // d
                    digitalWrite(E, LOW);       // e
                    digitalWrite(F, HIGH);      // f
                    digitalWrite(G, HIGH);      // g
                    digitalWrite(DP, LOW);      // DP
                    delay(5);
                    digitalWrite(DIGIT1, HIGH); // DIGIT1
                    digitalWrite(DIGIT2, LOW);  // DIGIT2
                    digitalWrite(A, LOW);       // a
                    digitalWrite(B, LOW);       // b
                    digitalWrite(C, LOW);       // c
                    digitalWrite(D, HIGH);      // d
                    digitalWrite(E, HIGH);      // e
                    digitalWrite(F, HIGH);      // f
                    digitalWrite(G, HIGH);      // g
                    delay(5);
                }
