# Data — Start Here

## Which file do I need?

**[Download DVM_Cleaned_Data.zip](https://github.com/shawnchen17035/DS4002-Project-3/releases/download/data-v1.0/DVM_Cleaned_Data.zip)**

This is the only data archive needed to run the notebook. It contains all 2,580 photographs and the three CSV files defining the training, validation and test sets. It is hosted in the original Project 3 repository because of its size.

## Option 1 — Google Colab (recommended)

1. [Open the starter notebook in Google Colab](https://colab.research.google.com/github/shawnchen17035/DS4002-CS3/blob/main/Scripts/Vehicle_Viewpoint_Starter.ipynb).
2. Save a copy to your Drive and select a GPU runtime if available.
3. Run sections 1 and 2. Section 2 automatically downloads and extracts the correct ZIP file.
4. Run section 3 to verify that the data loaded correctly.

**You do not need to download or unzip anything manually if the automatic download works.**

## Option 2 — If the automatic download fails

1. Click the download link above to save `DVM_Cleaned_Data.zip` to your computer.
2. Keep the ZIP intact; do not rename or extract it.
3. When section 2 of the Colab notebook prompts you to upload a file, choose `DVM_Cleaned_Data.zip`.
4. Wait for the notebook to finish extracting it, then continue with section 3.

Do not download GitHub's Source code (zip) or upload `manifest.csv` instead. Neither contains the photographs needed for training.

## What is inside the ZIP?

- `Photos/`: the vehicle photographs (300 × 300 pixels).
- `train_manifest.csv`: training records.
- `validation_manifest.csv`: validation records.
- `test_manifest.csv`: test records.

The notebook automatically locates these files. Each image's `Extracted_path` is relative to the dataset root containing `Photos/`.

## What are the other files in this Data folder?

These are reference files for exploring and understanding the dataset. You do not need to download them separately to run the Colab notebook.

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
