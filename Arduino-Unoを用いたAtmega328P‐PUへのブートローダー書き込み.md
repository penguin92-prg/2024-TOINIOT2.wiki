# 概要 <br>
Arduino Unoを書き込み装置として使用して、Atmega328P-PUへブートローダーを書き込む方法のメモ <br>
量産し放題！！ <br>
<br>
# 大まかな手順 <br>
1.Arduino ISPの書き込み <br>
2.配線 <br>
3.ブートローダー書き込み <br>
4.Lチカで動作確認 <br>
<br>
# 書き込み手順 <br>
## 1.Arduino ISPの書き込み <br>
スケッチ例から Arduino ISP を選択し、Arduino Uno へ Arduino ISPを書き込む <br>
<br>
![img-001_Arduino-ISP](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/14accee9-c585-467e-ba68-17923b94645c) <br>
[001] ファイル > スケッチ例 > 11.ArduinoISP > ArduinoISP <br>
<br>
![img-002](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/b4799655-733c-4b8b-896f-b10acd4b3504) <br>
[002] ArduinoISP を書き込む <br>
<br>
## 2.配線<br>
UnoのUSBを抜いてから、下の模式図の通りに配線する( コンデンサは22pF, 水晶発振子は16MHzのものを使用する) <br>
<br>
![img-003](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/9196de1c-0cd9-49b0-9564-55fe45c3f37f) <br>
[003] 配線の模式図 ( img : https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoToBreadboard/ ) <br>
> ### on Arduino Uno
> SCK:  13<br>
> MISO: 12<br>
> MOSI: 11<br>
> RST:  10<br>
## 3.ブートローダー書き込み <br>
UnoをPCに接続した後、ボードは書き込み対象のマイコンの種類を、書き込み装置はArduino as ISPを選択し、Atmega328P-PUへブートローダーを書き込む <br>
<br>
![img-004](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/e3356304-2f53-4451-9105-14b1c1f884fb) <br>
[004] ツール > 書き込み装置 > Arduino as ISP <br>
<br>
![img-005](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/e851c44b-9897-42f6-b7a0-c99456f1953e) <br>
[005] ツール > ブートローダを書き込む <br>
> **ブートローダー書き込みの前に必ず一度 PC と Arduino Uno との接続線を抜き差しすること!**<br>
<br>
## 4.Lチカで動作確認 <br>
Uno上のマイコンをブートローダーを書き込んだAtmega328P-PUに載せ替え、Lチカプログラムを書き込んでから、ビルトインLEDが点滅するかを確認する <br>
<br>
![img-006](https://github.com/nearfactory/2024-TOINIOT2/assets/164456890/bdc7efb5-235f-47c3-bc8a-9f31072ccd6b) <br>
[006] ファイル > スケッチ例 > 01.Basics > Blink <br>
<br>
LEDが点滅したら書き込み成功 <br>
<br>
<br>
# 参考文献
* https://geek.tacoskingdom.com/blog/45
* https://note.com/fisherkijima/n/nd7925a244047