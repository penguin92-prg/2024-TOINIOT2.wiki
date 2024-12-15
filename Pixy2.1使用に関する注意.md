# カメラ設定<br>
## PixyMon v2<br>
Pixy2 / Pixy2.1 の設定用のアプリケーションの使い方について解説していく<br>
> ダウンロードは [ココから](https://pixycam.com/downloads-pixy2/)<br>


Pixyを接続していないときは下のような灰色の画面が表示されるはず<br>
![image](https://github.com/user-attachments/assets/81f685e6-c8c6-43cb-9547-6d0888bf2bca)<br><br>
ここでPixyを接続すると下のようにPixyカメラの映像がライブで見ることができるようになる<br>
![image](https://github.com/user-attachments/assets/e94fb326-06e5-4df2-9636-4940ba1fd484)<br><br>
この状態で、上部のメニューバーから歯車のマークで表示されている `Configure Parameters` をクリックすると設定ウィンドウが開く<br>
![image](https://github.com/user-attachments/assets/6f7b9729-7283-4a09-acb0-5202036a30f1)<br><br>
### `Tuning`
セットした`Signature`のしきい値範囲などを設定するタブ<br>
値が大きいほど、その`Signature`と認識する色範囲が広いため、値を大きくしすぎると画面全部がその`Signature`と認識されてしまうため注意する<br>
また、一番下の`Camera brightness`はカメラの明るさを変更できる<br>
試合会場の環境光の強さによって値を変更する必要があるため注意すること<br>
### `Expert`
カメラでの色認識にあたり、詳細な設定をするタブ<br>
`Max blocks`は基本的に`最大値=100`でいいが、`Max blocks per signature`の値は必ず確認しておくこと<br>
この値を変更することで、「各`Signature`あたりいくつのブロックを見ることができるか」を設定することができる<br>
もしこれを1にした場合、各`Signature`の最も広い面積の部分だけが認識され、他の部分は無視される、というようなことになる<br>
`LED brightness`はPixy本体についているSMDのLEDの明るさを調整する値<br>
車検前には必ず0にしておくこと。発光部品として車検に引っかかってしまう可能性が高い<br>
### `Camera`
カメラのカメラとしての機能に関する設定タブ<br>
`Auto ～`は基本的にすべて**チェックを外す**こと<br>
自動明るさ調整などを入れておくと、試合中にカメラの認識する明るさが変わってしまい、色認識がうまくいかなくなってしまうため、オフにしておくのが望ましい<br>
ただし`Auto White Balance on power-up`に関してはチェックを入れておいた方がいい (気がする)<br>
これは電源投入時のみのホワイトバランス調整なので、試合中に変更されてしまう恐れがないため、色認識のしやすさのためにもオンにしておいた方がいい (気がする)<br>
### `Interface`
`Data out port`でカメラとの通信方法を選択することができる<br>
Arduino系列マイコンとの標準接続方法はSPI通信（SSなし）であるが、他にもSPI（SSあり）、I2C、UARTなどが使用可能である<br>
使用する接続方法を確認して、必ず接続前に設定を変更しておくこと<br>
**この設定を忘れていたために接続ができないというミスが起こりやすい!!**
> **もしも`Interface`タブが表示されていなかったら**<br>
カメラのファームウェアが「LEGO用」になっている可能性が高い<br>
その場合は[ココ](https://pixycam.com/downloads-pixy2/)から`Pixy2 general firmware`をダウンロードして、ファームウェアの焼き直しを行うべし<br>
やり方は[ココ](https://docs.pixycam.com/wiki/doku.php?id=wiki:v2:uploading_new_firmware)を参照のこと<br>

> **`OK`または`Apply`をクリックするとエラーメッセージが表示されるとき**<br>
最上部の`PixyMon Parameters (saved on computer)`タブを開き、`Document folder`を指定しなおす<br>
フォルダ名の文字化けが原因で発生するエラーであるため、再度設定しなおしたら案外すんなりいける<br>

# 接続時<br>
** 接続はUSBケーブルかフラットケーブルかのどちらか一方** でおこなうこと!
両方接続すると、最悪の場合、Pixyの内部で電源どうしの衝突が起こり、Pixyの恒久的な損傷となってしまう<br>