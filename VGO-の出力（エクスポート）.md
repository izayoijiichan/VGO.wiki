すべての設定が完了しましたらVGOファイル (.vgo) を出力します。

![image1](https://github.com/izayoijiichan/VGO/blob/main/Documentation~/UniVGO/Images/501_Export.png)

Hierarchy にて 出力したい GameObject を選択します。

Inspector の`Vgo Generator`の`Export VGO`ボタンを押下します。

![image2](https://github.com/izayoijiichan/VGO/blob/main/Documentation~/UniVGO/Images/500_Export.png)

出力条件を設定します。

|名前|選択肢|
|:---:|:---|
|Geometry Coordinates|Left Hand: 左手系<br>Right Hand: 右手系|
|UV Coordinates|Bottom Left: 左下<br>Top Left: 左上|
|JSON or BSON|JSON<br>BSON|
|Crypt Algorithms|None: 暗号化なし<br>AES<br>Base64|

Unity用に最適化する場合には  
`Geometry Coordinates` を `Left Hand` に、  
`UV Coordinates` を `Bottom Left` にします。

（既定値がそうなっています。）

最後に`Export`ボタンを押下します。

エラーがなければ、VGOファイルが指定したフォルダーに出力されます。  
エラーが発生している場合は、Console にエラー内容が表示されます。
