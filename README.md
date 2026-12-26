# MNU Course Datasets

Datasets for my courses at Maqsut Narikbayev University. Each course has its own folder.

| Course | Folder |
|---|---|
| Machine Learning | `machine-learning/` |

## How to load a dataset

```python
import pandas as pd

DATASET_URL = "https://raw.githubusercontent.com/adi1zhexen0v/mnu-course-datasets/main/machine-learning/lecture_1/taxi_wait.csv"
df = pd.read_csv(DATASET_URL)
```
