#include <SoftwareSerial.h>
#include <Adafruit_PWMServoDriver.h>

SoftwareSerial bt(10, 11);
Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver(0x40);

#define Min 150
#define Max 600

int ca1 = 90, ca2 = 90, ca3 = 180,ca4 = 10;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  pwm.begin();
  pwm.setPWMFreq(60);
  pwm.setPWM(12, 0, map(0, 0, 180, Min, Max));
  pwm.setPWM(13, 0, map(180, 0, 180, Min, Max));
  pwm.setPWM(14, 0, map(90, 0, 180, Min, Max));
  pwm.setPWM(15, 0, map(90, 0, 180, Min, Max));
}

void loop() {
  if (bt.available() >= 6) {
    byte buf[6];
    bt.readBytes(buf, 6);
    if (buf[0] == 170 && buf[1] == 85) {
      Serial.print(buf[2]);
      Serial.println(buf[3]);
      if(buf[2] == 16){
        ca1 = constrain(ca1 + 3, 0, 180);
        pwm.setPWM(14, 0, map(ca1, 0, 180, Min, Max));
      }
      else if(buf[2] == 64){
        ca1 = constrain(ca1 - 3, 0, 180);
        pwm.setPWM(14, 0, map(ca1, 0, 180, Min, Max));
      }
      else if(buf[2] == 128){
        ca2 = constrain(ca2 - 3, 0, 180);
        pwm.setPWM(15, 0, map(ca2, 0, 180, Min, Max));
      }
      else if(buf[2] == 32){
        ca2 = constrain(ca2 + 3, 0, 180);
        pwm.setPWM(15, 0, map(ca2, 0, 180, Min, Max));
      }
      else if(buf[3] == 16){
        ca3 = constrain(ca3 + 3, 0, 180);
        pwm.setPWM(13, 0, map(ca3, 0, 180, Min, Max));
      }
      else if(buf[3] == 64){
        ca3 = constrain(ca3 - 3, 0, 180);
        pwm.setPWM(13, 0, map(ca3, 0, 180, Min, Max));
      }
      else if(buf[3] == 128){
        ca4 = constrain(ca4 + 3, 0, 60);
        pwm.setPWM(12, 0, map(ca4, 0, 60, Min, Max));
      }
      else if(buf[3] == 32){
        ca4 = constrain(ca4 - 3, 0, 60);
        pwm.setPWM(12, 0, map(ca4, 0, 60, Min, Max));
      }
    }
  }
}
