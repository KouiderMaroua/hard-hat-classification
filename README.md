
# Hard Hat Compliance Classification

Classifies cropped heads as "helmet" or "no helmet" using transfer learning (MobileNetV3, PyTorch).

## Data
[Hard Hat Detection](https://www.kaggle.com/datasets/andrewmvd/hard-hat-detection) (CC0). Data is split by image, so one photo never appears in two sets.

## Test results (1,675 crops)
| Class | Precision | Recall | F1 |
|---|---|---|---|
| Helmet | 0.988 | 0.986 | 0.987 |
| No helmet | 0.974 | 0.977 | 0.976 |

Accuracy: 98.3%
## Confusion matrix 
![Confusion matrix](confusion_matrix.png)
## Limitations
The model needs an already cropped head and does not locate people in a full image. Helmet crops were downsampled to 2 per bare head. Not tested on petroleum sites.

## How to run
Open the notebook on Kaggle, add the dataset, enable GPU and Internet, then Run All.
