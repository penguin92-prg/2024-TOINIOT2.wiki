# 回路 <br>
## レベル変換 (必須) <br>
Teensy側のGPIO電圧は3.3Vであるのに対し、AtMegaのGPIO電圧は5Vだから、そのままピンを繋ぐとTeensyが壊れてしまう <br>
→レベル変換回路を介して適切な電圧に変換する必要がある <br>
### レベル変換回路の組み方 <br>
NMOSの各ピンについて、<br>
・Gに3.3V <br>
・SにTeensy側(3.3V)の入出力 <br>
・DにAtMega側(5V)の入出力 <br>
をつなぐ<br>
![level_convert_schematic_2](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/8289ff64-5449-447b-b3b1-b62f749609ac) <br>

# プログラム <br>
・それぞれのマイコンから、自身のマイコン名+ループ回数を送信するプログラム <br>
・UART部分のコードはI2Cと似ており、特に注意することはない <br>
## Teensy側
```c++
// UART Teensy側プログラム
void setup(){
  Serial.setup(9600);
  Serial1.setup(9600);
}

void loop(){
  while(Serial1.available()){
    Serial.print(static_cast<char>(Serial1.read()));
  }

  static int count=0;
  std::string str = "Teensy" + count;
  Serial1.println(str.c_str());
  count++;

  delay(50);
}

```
## AtMega側
```c++
// UART AtMega側プログラム
void setup(){
  Serial.begin(9600);
  Serial1.begin(9600);
}

void loop(){
  while(Serial1.available()){
    Serial.print(static_cast<char>(Serial1.read()));
  }

  static int count = 0;
  std::string str = "AtMega" + count;
  Serial1.println(str.c_str());
  count++;
  delay(50);
}
```