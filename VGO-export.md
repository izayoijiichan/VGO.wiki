When all settings are completed, export the VGO file (.vgo).

![image1](https://github.com/izayoijiichan/VGO/blob/main/Documentation~/UniVGO/Images/501_Export.png)

Select the GameObject you want to output in Hierarchy.

Click the `Export VGO` button of `Vgo Generator` in Inspector.

![image2](https://github.com/izayoijiichan/VGO/blob/main/Documentation~/UniVGO/Images/500_Export.png)

Set the export condition.

|name|choices|
|:---:|:---|
|Geometry Coordinates|Left Hand<br>Right Hand|
|UV Coordinates|Bottom Left<br>Top Left|
|JSON or BSON|JSON<br>BSON|
|Crypt Algorithms|None<br>AES<br>Base64|

When optimizing for Unity, set `Geometry Coordinates` to `Left Hand` and `UV Coordinates` to `Bottom Left`.

(The default value is so.)

Finally, click the `Export` button.

If there are no errors, the VGO file will be output to the specified folder.  
If an error has occurred, the Console will display the details of the error.
