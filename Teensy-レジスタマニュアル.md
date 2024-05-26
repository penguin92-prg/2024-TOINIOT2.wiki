
すべての情報は Arm Cortex-M7 600MHz Reference Manual を参照しています。<br>
確実な情報はそちらを参照してください<br>
[Check the reference document](https://www.st.com/ja/microcontrollers-microprocessors/stm32h7s7l8.html#documentation)

# ADC関連 | analogRead()など
> 参考: リファレンスドキュメント P.1161～

## ADC_SMPR1 | ADC sample time register 1
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR1/ADC_SMPR1-1.png)
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR1/ADC_SMPR1-2.png)
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR1/ADC_SMPR1-3.png)
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR1/ADC_SMPR1-4.png)

### Bit 31 | SMPPLUS
0: ADC用クロックの速度を変更しない

1: ADC用クロックの速度を本来の2.5クロックから3.5クロックへ変更する（ADC_SMPR1, ADC_SMPR2レジスタに適用）

### Bit 29:0 | SMPx [2:0]
各ADCチャンネルごとにサンプリング時間をソフト的に設定するビット。

000:   2.5 クロック<br>
001:   6.5 クロック<br>
010:  12.5 クロック<br>
011:  24.5 クロック<br>
100:  47.5 クロック<br>
101:  92.5 クロック<br>
110: 247.5 クロック<br>
111: 640.5 クロック<br>

## ADC_SMPR2 | ADC sample time register 2
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR2/ADC_SMPR2-1.png)
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR2/ADC_SMPR2-2.png)
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR2/ADC_SMPR2-3.png)
![](https://github.com/Toiniot2-Wakayama/2024-TOINIOT2/blob/main/Wiki/Teensy-%E3%83%AC%E3%82%B8%E3%82%B9%E3%82%BF/ADC_SMPR2/ADC_SMPR2-4.png)

### Bit 26:0 | SMPx [2:0]
各ADCチャンネルごとにサンプリング時間をソフト的に設定するビット。

設定値は ADC_SMPR1 の Bit 29:0 | SMPx [2:0] を参照。