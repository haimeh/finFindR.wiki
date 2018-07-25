
# Concatenate Reference Data
Even tho finFindR uses all the finFindR.Rdata files found inside the directory specified in the __Reference Image Directory__ box and all of its sub directories,
you may wish to join together the data you have been referencing into a single directory for orginazational purposes.
<br />
For example the root directory would be "12_09_14_finFindR-Crops\"
<br />
Press the __Concatenate Reference Data__ in the upper left.
When finished, a popup will indicate that the finFindR.Rdata files have been successfuly combined and saved in the directory specified as the __Reference Image Directory__:<br />
```bash
└───12_09_14_finFindR-Crops
    │
    ├───finFindR.Rdata
    │
    ├───S1_07-13-15
    │   └───101EOS1D
    │           S1 S1 006_1.jpg
    │           S1 S1 007_1.jpg
    │           S1 S1 008_1.jpg
    │           S1 S1 009_1.jpg
    │           S1 S1 010_1.jpg
    │           S1 S1 010_2.jpg
    │           finFindR.Rdata
    │
    └───S3_07-15-15
        └───101EOS1D
                S3 S1 002_1.jpg
                S3 S1 002_2.jpg
                S3 S1 003_1.jpg
                S3 S1 003_2.jpg
                S3 S1 004_1.jpg
                S3 S1 005_1.jpg
                finFindR.Rdata
```
<br />
Now create a new directory to hold the images and the newly created finFindR.Rdata file.
<br />

```bash
└───12_09_14_NewCatalogue
        S3 S1 002_1.jpg
        S3 S1 002_2.jpg
        S3 S1 003_1.jpg
        S3 S1 003_2.jpg
        S3 S1 004_1.jpg
        S3 S1 005_1.jpg
        S1 S1 006_1.jpg
        S1 S1 007_1.jpg
        S1 S1 008_1.jpg
        S1 S1 009_1.jpg
        S1 S1 010_1.jpg
        S1 S1 010_2.jpg
        finFindR.Rdata
```