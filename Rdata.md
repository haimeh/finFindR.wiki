
# Rdata
## Loading Previously Catalogued Images
By selecting Rdata as the Input Type you will be presented the __Load Rdata__ button which loads in a previously saved catalogue.<br />
In the __Query Directory__ box, provide a path containing a finFindR.Rdata save file; such as "12_09_14_finFindR-Crops\S1_07-13-15\101EOS1D" from the above example.
<br /><br />
The Rdata files are also used in the __Reference Image Directory__ box by providing a path containing a finFindR.Rdata save file. The reference directory will also iterate through all sub directories, unlike the Query directory, to find finFindR.Rdata files, so by providing the root directory like "12_09_14_finFindR-Crops\", the app will load in all Rdata from the 2 sub directories.
```bash
└───12_09_14_finFindR-Crops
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