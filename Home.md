Follow setup instructions here

https://github.com/dczulada/clinical_quality_language/tree/master/Src/java

This step will compile the code. (Note, all these commands will be run in the **clinical_quality_language/Src/java** directory)
You will want to make sure you are on the **refine_data_requirement_parsing** branch for the updated code.

`./gradlew build`

This will run the update script

`./gradlew :elm-fhir-cli:run --args="/Users/dczulada/Desktop/Code/USCDI/SampleMeasures/CMS69"`

The path that you pass in as an argument is the directory of an unzipped FHIR measure.  Below is what the unzipped directory will look like.

![Screenshot 2023-12-22 at 12 03 36 PM](https://github.com/dczulada/clinical_quality_language/assets/8173551/9aac758b-d272-46df-ac3d-495557c7057b)

After running the script, a "rebundled" measure will be added to the directory.

![Screenshot 2023-12-22 at 12 03 17 PM](https://github.com/dczulada/clinical_quality_language/assets/8173551/45660ca0-d067-4cc0-bbf7-05d1a91ed8ab)





