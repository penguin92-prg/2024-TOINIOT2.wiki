## 2023年度に作成したマニュアル（各自で確認してね）
[PIC12F683 プログラム方法 [2023ver.]](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Power-Protection/PIC12F683%20%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E3%83%9E%E3%83%8B%E3%83%A5%E3%82%A2%E3%83%AB.pdf)

[MOSFETとは何か [2023ver.]](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Power-Protection/What's%20MOSFET.pdf)

## 概略
PICマイコンは他のArduino系マイコンやESP系マイコン、STM系マイコン、teensyなどと比較しても特殊なマイコンの1つとして知られています。<br>
PICマイコンは、基本的にデフォルトで関数が用意されておらず、GPIOを使用したり他マイコンと通信したりするにはプログラムでレジスタ自身をたたく必要があります。<br>
また、書き込み方法も独特で、通常はPICKitと呼ばれる書き込み機を使用して書き込みを行います。PCとUSB線で単純に接続しただけではプログラムが書き込めません（通常ならばUSB線での接続もPICマイコンにポートがないので不可能ですが）<br>
プログラムは、MPLAB X IDEというプラットフォームを使用して作成します。また、PICマイコンへのプログラム書き込みもこのプラットフォームからPICKitを介して行います。<br>

## 2024-Power での書き込み方法
1. 書き込みの設定画面で「Programmer」→「Settings」から「Power」のなかで、Voltageを3.3にする。
2. 電源基板のスイッチがオフになっていることを確認する。（オンになっている場合、電気が電源基板からPCへ逆流する可能性があります）
3. PICKitの1番ピン（▼印）から5番ピンまでをすべて順番通りに基板のピンソケットに差す。
4. 書き込みを開始する。

## プログラム 2023ver.

```

```