# 概要
ESP32系のマイコンを内蔵した **UnitCamS3** の使い方についてのメモ<br>
Pixyよりも安い、小さい。ヤッター！<br>
<br>
# 工場出荷状態に戻す
**とりあえず[ココ](https://docs.m5stack.com/ja/guide/wifi_camera/m5cams3/m5cams3)読めばわかるはず**<br>
1. ファームウェア書き込みツール「M5Burner」をインストール
  [インストーラー (Windows)](https://m5burner-cdn.m5stack.com/app/M5Burner-v3-beta-win-x64.zip)
2. インストールが完了したら、検索欄に「UnitCamS3」と入力
> ❗「UnitCamS35MP」は別のカメラである点に注意
3. ファームウェアをダウンロード
4. カメラをPCに接続した状態で「Burn」をクリックして工場出荷状態に戻す
5. WiFi対応デバイスで「UnitCamS3-Wifi」に接続し、ブラウザで `192.168.4.1` にアクセス
6. Streamを押してリアルタイムの映像を見ることができるよ