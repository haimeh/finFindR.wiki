
# Cataloguing New Images
Once Data is in the Query Session from tracing the images in the directory specified in __Query Directory__  [Image](https://github.com/haimeh/finFindR/wiki/Image) 
 (or after editing data from a previous save [Rdata](https://github.com/haimeh/finFindR/wiki/Rdata))
 you can save the hash and trace data for the Query Directory via the __Save Session Rdata__ button in the top left.<br />
This will add a file named __finFindR.Rdata__ as bellow. A popup will indicate when the save is complete.
The finFindR.Rdata file saves the names for each image and associates them with an id (unnamed is default) and neural hash, 
thus if you rename an image, the saved name inside thefinFindR.Rdata file will no longer be linked with the renamed image.
<br />
```bash
└───12_09_14_finFindR-Crops
    ├───S1_07-13-15
    │   └───101EOS1D
    │           S1 S1 006_1.jpg
    │           S1 S1 007_1.jpg
    │           S1 S1 008_1.jpg
    │           S1 S1 009_1.jpg
    │           S1 S1 010_1.jpg
    │           S1 S1 010_2.jpg
    │           finFindR.Rdata
```
