# Data Dictionary

Each row in `manifest.csv` represents one photograph. This student-facing manifest retains all 2,580 records from the final Project 3 dataset and the following columns.

| Column | Description |
| --- | --- |
| Review_ID | Reviewed listing identifier; three images share each ID |
| Body_type | Target category: Sedan, SUV or Pickup |
| Class_id | Numeric target label: Sedan = 0, SUV = 1, Pickup = 2 |
| Maker | Vehicle manufacturer |
| Genmodel | Vehicle model name |
| Genmodel_ID | Vehicle model identifier used to group data splits |
| Adv_ID | Original advertisement identifier |
| View | Front, Side or Rear |
| Image_ID | Original photograph identifier |
| Extracted_path | Photograph path relative to the extracted archive's dataset root |
| Split | Fixed partition: train, validation or test |

Use the photographs as model inputs and body type as the target. Do not use filenames or metadata as predictive features: they may encode the target. Use viewpoint for evaluation and preserve the supplied splits. Identifiers are categorical, not numeric measurements.
