# Data

This case study uses a cleaned subset of DVM-CAR containing 2,580 photographs from 860 vehicle listings. Every listing includes one front, one side and one rear photograph. Images are 300 × 300 pixels.

## Download

1. Download [DVM_Cleaned_Data.zip](https://github.com/shawnchen17035/DS4002-Project-3/releases/download/data-v1.0/DVM_Cleaned_Data.zip).
2. Extract the archive and keep the `Photos/` directory and the accompanying CSV files together.
3. Use [manifest.csv](manifest.csv) to explore the metadata, or use the original partition manifests included in the archive: `train_manifest.csv`, `validation_manifest.csv` and `test_manifest.csv`.
4. Locate each photograph using its `Extracted_path`, relative to the dataset root containing `Photos/`.

The image archive is hosted separately because of its size. Download the named ZIP, not the automatically generated GitHub source-code ZIP.

## Files

| File | Description |
| --- | --- |
| [manifest.csv](manifest.csv) | All cleaned image records, selected metadata fields and original split assignments |
| [Data_Dictionary.md](Data_Dictionary.md) | Explanation of each column in the student-facing manifest |
| [split_config.json](split_config.json) | Original grouped-split configuration |
| [DATA_LICENSE.txt](DATA_LICENSE.txt) | Dataset attribution and license |

## Fixed partitions

| Partition | Listings | Images |
| --- | ---: | ---: |
| Training | 595 | 1,785 |
| Validation | 131 | 393 |
| Test | 134 | 402 |
| Total | 860 | 2,580 |

The partitions are grouped by vehicle model (`Genmodel_ID`), not randomly by photograph. Keep these assignments unchanged to avoid model overlap between partitions. Use validation data for model selection and test data for final evaluation.

## Explore the data

Investigate the distribution of body types, check the number of photographs per viewpoint and consider whether the dataset represents vehicles encountered by an online marketplace. Remember that photographs of the same listing are related.

## Source and license

The original dataset is [DVM-CAR](https://deepvisualmarketing.github.io/) by Jingmin Huang, Bowei Chen, Lan Luo, Shigang Yue and Iadh Ounis. The cleaned subset was prepared by Jian-siang (Shawn) Chen and Zichen Luo for DS4002 Project 3. Processing included filtering, human visual review, duplicate exclusion and grouped splitting.

The underlying data are licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), separately from the repository's code license. Use the photographs for this noncommercial educational exercise.
