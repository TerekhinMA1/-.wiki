* * 
[arduino.pdf](https://github.com/TerekhinMA1/-/files/8973516/arduino.pdf)
Welcome to the - wiki!
//подключение библиотек
#include "EasyNextionLibrary.h"
#include "DHT.h"
#include <MHZ.h>

//оперделяем переменные 
//свет
#define led1 4
#define led2 5
#define led3 6
//насос
#define nasos 7
//температура и влажность
#define DHTPIN 5
#define DHTTYPE DHT22
//угл. газ.
#define CO2_IN 9
//датчик уровня воды
#define voda_up 2
#define voda_down 3

//определяем классы
EasyNex myNex(Serial);
// обьявляем обьект dht с параметрами
DHT dht (DHTPIN, DHTTYPE);
MHZ co2 (CO2_IN, MHZ19B);

void setup() {
myNex.begin(9600);
Serial.begin(9600);
dht.begin();

//определяем пины на input-output
pinMode (led1, OUTPUT);
pinMode (led2, OUTPUT);
pinMode (led3, OUTPUT);
pinMode (nasos, OUTPUT);
pinMode (CO2_IN, INPUT);
pinMode (voda_up, INPUT_PULLUP);
pinMode (voda_down, INPUT_PULLUP);

}

void loop() {
  // слушаем дисплей 
  myNex.NextionListen();
  

}
//проверка уровня выды
void water_check() {
  if (digitalRead(voda_up) == HIGH&&digitalRead(voda_down) == HIGH) {
    myNex.writeNum("waterCheck.txt", "full");
  }
  else if (digitalRead(voda_up) == LOW&&digitalRead(voda_down) == HIGH) {
    myNex.writeNum("waterCheck.txt", "half");
  }
  else if (digitalRead(voda_up) == LOW&&digitalRead(voda_down) == LOW) {
    myNex.writeNum("waterCheck.txt", "empty");
  }
  else if (digitalRead(voda_up) == HIGH&&digitalRead(voda_down) == LOW) {
    myNex.writeNum("waterCheck.txt", "error");
  } 
}
//ручной режим вкл. света
void trigger0(){
  digitalWrite(led1, !digitalRead(led1));
}
void trigger1(){
  digitalWrite(led2, !digitalRead(led2));
}
void trigger2(){
  digitalWrite(led3, !digitalRead(led3));
}

//датчик температуры и владности
void trigger3(){
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  myNex.writeNum("x0.val", h);
  myNex.writeNum("x1.val", t);

  int ppm_pwm=co2.readCO2PWM();
  myNex.writeNum("x2.val", ppm_pwm);

  water_check();
}

void trigger4(){
  digitalWrite(nasos, HIGH);
}