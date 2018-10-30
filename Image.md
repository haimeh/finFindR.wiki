
# Image
## Cataloguing New Images
By selecting Image as the Input Type you will be presented the __Trace Fin__ button which begins the cataloging process:<br />
![alt text](procImg/imagePanel.PNG) <br />
This is when the tracing of the back edge takes place as well as running the neural net to generate the hash used for matching against other individuals.<br />
In the __Query Directory__ box, provide a path containing some cropped images; such as "12_09_14_finFindR-Crops\S1_07-13-15\101EOS1D" from the above example.
When you begin, a progress bar will appear in the lower right.<br />
Typicaly, the process runs at about 1 image every 2 seconds.<br />
<br />
## Remember to Save!
When complete, save via the [__Save Query Rdata__](https://github.com/haimeh/finFindR/wiki/saveSession) button in the top left.<br />
This will add a file named __finFindR.Rdata__ as bellow. A popup will indicate when the save is complete.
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
