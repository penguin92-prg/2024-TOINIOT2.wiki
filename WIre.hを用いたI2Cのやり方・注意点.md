# 概要
# 回路上の注意点
・同じSDA・SCLに繋ぐマスターは1台のみにする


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
## A:Wire.write(uint8_t data); <br> B:Wire.write(const uint8_t *data, size_t quantity);
引数に指定したデータをbeginTransmission()した相手に送信する<br>
他にも様々な関数がオーバーライドされているが、最終的にすべてこれに行き着く<br>
### 使い方
・A:引数に送信するuint8_t型のデータを指定する<br>
・B:第一引数に送信するuint8_t配列の先頭アドレス、第二引数に要素数を指定する<br>
<br>
<br>
# スレーブ側
<br>
<br>
### Wire.begin(uint8_t address);  
使い方  
・基本はマスター側と同じ  
・引数で指定したアドレスとしてI2C通信を開始する  
注意点  
・I2Cの仕様上、アドレスには7ビットしか使えないため 0x00 ~ 0x80 の範囲にする  
・アドレスは他のスレーブと被らない値に指定する
### 

## 番外編
### 数値データを無理やり文字列に変換する