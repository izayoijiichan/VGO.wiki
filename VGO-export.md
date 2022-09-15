When all settings are completed, export the VGO file (.vgo).

![image1](https://github.com/izayoijiichan/vgo2/blob/main/Documentation~/UniVGO/Images/501_Export.png)

Select the GameObject you want to output in Hierarchy.

Set the export condition of Inspector's `Vgo Generator`.

|name|choices|
|:---:|:---|
|Geometry Coordinates|Left Hand<br>Right Hand|
|UV Coordinates|Bottom Left<br>Top Left|
|JSON or BSON|JSON<br>BSON|
|Crypt Algorithms|None<br>AES<br>Base64|

When optimizing for Unity, set `Geometry Coordinates` to `Left Hand` and `UV Coordinates` to `Bottom Left`.

(The default value is so.)

Finally, click the `Export VGO` button.

If there are no errors, the VGO file will be output to the specified folder.  
If an error has occurred, the Console will display the details of the error.
