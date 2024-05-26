# 概要
Wire.hを用いて
動作確認済み環境<br>
・マスター : Teensy4.1<br>
・スレーブ : XIAO ESP32C3<br>
### 注意点<br>
・同じSDA・SCLに繋ぐマスターは1台のみにする(回路)<br>
　→ 複数のマスターが同じSDA・SCLに繋ぐと信号が狂って正常に通信できなくなる<br>
・一度の送受信のデータは260バイト以下にする<br>
　→ 送信・受信バッファのサイズが260バイトで、それより大きいサイズのデータを一度にやりとりすることはできない<br>


# マスター側

## Wire.begin();  
I2C通信を開始する
### 使い方  
・setup()内で、I2Cのすべての通信の前に書く（必須）  
<br>
<br>
## Wire.beginTransmission(uint8_t address);
指定したアドレスとの通信準備をする
### 使い方
・addressに通信したいスレーブのアドレスを指定する
<br>
<br>
## A : Wire.write(uint8_t data); <br> B : Wire.write(const uint8_t *data, size_t quantity);
引数に指定したデータを送信バッファの末尾に追加する<br>
他にも様々な関数がオーバーライドされているが、最終的にすべてこれに行き着く<br>
### 使い方
・A : 引数に送信するuint8_t型のデータを指定する<br>
・B : 第一引数に送信するuint8_t配列の先頭アドレス、第二引数に要素数を指定する<br>
### 注意点
・送信バッファに追加するデータは合計260バイト以下にする<br>
<br>
<br>
## Wire.endTransmission();<br>
送信バッファに溜まったデータを送信する<br>
<br>
<br>
# スレーブ側<br>
## Wire.begin(uint8_t address);<br>
引数で指定したアドレスとしてI2C通信を開始する
### 使い方<br>
・引数にアドレスを指定する<br>
### 注意点<br>
・I2Cの仕様上、アドレスには7ビットしか使えないため 0x00 ~ 0x80 の範囲にする<br>
・アドレスは他のスレーブと被らない値に指定する<br>
<br>
<br>
## Wire.onReceive();<br>
マスターからデータを受信したときに実行する関数を指定する<br>
### 使い方<br>
・受信時に実行したい関数を引数に指定する<br>
### 注意点<br>
・引数に指定する関数は`void {関数名}(int {受信したデータサイズを格納する変数名});`の形で宣言・定義する<br>
・引数に記述するのは実行したい関数名だけでいい (便利)<br>
<br>
<br>
## Wire.available();<br>
受信バッファのデータサイズを調べる<br>
### 使い方<br>
・主にonReceive()のコールバック関数内で使用する<br>
<br>
<br>
## Wire.read();<br>
受信バッファから1バイト読み出す<br>
### 使い方
・Wire.available()と組み合わせて下のように書くことで、受信バッファの中身を全て読み出すことができる<br>
```C++
while(Wire.available()>0){
  Serial.print(Wire.read());
}
```
<br>
<br>

# Teensy4.1 - ESP32C3間でのI2Cサンプル
Teensy4.1 - ESP32C3間で、マスターからの送信・送信リクエストの処理を行うサンプルコード<br>
## Teensy4.1(マスター)側コード
```c++
// Teensy4.1(マスター)側サンプルコード
#include<string>

#include<Wire.h>

constexpr uint8_t ESP32C3_ADDR = 0x32;

void setup() {
  Serial.begin(9600);
  Serial.println("Teensy4.1");

  Wire.begin();
}

void loop() {
  static int count=0;
  count++;
  std::string send_str = "Teensy4.1 : " + std::to_string(count);

  // スレーブへデータを送信
  int previous_send_ms = millis();
  Wire.beginTransmission(ESP32C3_ADDR);
  Wire.write(send_str.c_str());
  Wire.endTransmission();
  int send_ms = millis() - previous_send_ms;

  // スレーブへデータをリクエスト
  int previous_receive_ms = millis();
  std::string receive_str="";
  Wire.requestFrom(ESP32C3_ADDR,128);
  unsigned char received_size = Wire.read();
  for(int i=0;i<received_size;i++){
    char c = Wire.read();
    receive_str += c;
    if(c=="\0") break;
  }
  int receive_ms = millis() - previous_receive_ms;

  // 送信・受信したデータを出力
  Serial.printf("Send : \"%s\"(%dms),  Receive : \"%s\"(%dms) \n", send_str.c_str(), send_ms, receive_str.c_str(), receive_ms);

  delay(100);
}
```
## ESP32C3(スレーブ)側コード
```c++
// ESP32C3(スレーブ)側サンプルコード
#include<Wire.h>

constexpr uint8_t ESP32C3_ADDR = 0x32;

int send_ms=0;
int receive_ms=0;

std::string send_str="";
std::string receive_str="";

void setup() {
  Serial.begin(9600);
  Serial.println("ESP32C3");

  Wire.begin(ESP32C3_ADDR);
  Wire.onReceive(receiveEvent);
  Wire.onRequest(requestEvent);
}

void loop() {
  Serial.printf("Send : \"%s\"(%dms), Receive : \"%s\"(%dms) \n", send_str.c_str(), send_ms, receive_str.c_str(), receive_ms);
  delay(100);
}

// マスターからの送信に対するコールバック関数
void receiveEvent(int size){
  int previous_receive_ms = millis();

  receive_str = "";
  while(Wire.available()>0){
    char c = Wire.read();
    receive_str += c;
  }

  receive_ms = millis() - previous_receive_ms;

  return;
}

// マスターからのリクエストに対するコールバック関数
void requestEvent(){
  int previous_send_ms = millis();
  static int count=0;
  
  send_str = "ESP32C3 : " + std::to_string(count/2) + "\0";
  auto length = static_cast<char>(send_str.length());
  send_str =  length + send_str;
  count++;
  Wire.write(send_str.c_str());

  send_ms = millis() - previous_send_ms;

  return;
}
```
<br>
<br>

# 番外編<br>
### `double`等の数値データを無理やり`*uint8_t`に変換する<br>
割と危険な方法ではあるが、ポインタの型を変換することで無理やり変換してデータを詰めることができる<br>

サンプル
```c++
#include<iostream>

using uint8_t = unsigned char;

using namespace std;

int main(){
    double val[] = {0.8, 1.6, 3.2, 6.4, 12.8, 25.6};

    // double配列の先頭アドレスをuint8_t*に変換してptrへ代入
    auto ptr = reinterpret_cast<uint8_t*>(val);
    // 後から復元するために元配列のサイズ(バイト)を保存
    auto element = sizeof(val) / sizeof(double);
    auto size = (sizeof(double) / sizeof(uint8_t)) * element;

    // ポインタを再度変換して復元する
    auto *reverse = reinterpret_cast<double*>(ptr);

    // 元の値を出力
    cout << "val:";
    for(auto x : val) cout << x << " ";
    cout << endl;

    // 元配列のサイズを出力
    cout << "size:" << size << endl;

    // 変換後の配列を文字列として表示
    cout << "str:";
    for(int i=0;i<size;i++) cout << ptr[i];
    cout << endl;
  
    // 元配列を復元して出力 
    cout << "reverse:"; 
    for(int i=0;i<element;i++) cout << reverse[i] << " ";

    return 0;
}
```