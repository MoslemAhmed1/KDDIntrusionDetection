# Network Intrusion Detection

Can a model look at a network connection and tell if it's an attack? This notebook trains a few of them on the NSL-KDD dataset. I made it during my machine learning internship at the National Telecommunication Institute.

Every connection goes into one of five classes:

| Class | Meaning |
| --- | --- |
| Normal | nothing wrong |
| DoS | flooding a service until it stops responding |
| Probe | scanning the network for weak spots |
| R2L | getting in from a remote machine |
| U2R | a normal user gaining root access |

## How it works

1. Explore the data: class balance, skewed features and outliers
2. Group correlated features, then scale them and reduce them with PCA
3. Keep the 14 most important numerical features, plus the encoded categorical ones
4. Balance the training classes with SMOTE, since some attacks are very rare
5. Train and compare the models, then tune most of them with grid search

## Results

First, on 20% of the training file that I held out:

| Model | Accuracy | Macro F1 |
| --- | --- | --- |
| Hist Gradient Boosting | 99.92% | 0.978 |
| XGBoost | 99.89% | 0.954 |
| Random Forest | 99.87% | 0.951 |
| Decision Tree | 99.79% | 0.970 |
| KNN (not tuned) | 99.19% | 0.825 |

Looks almost perfect, but those rows come from the same file the models trained on. NSL-KDD has a separate test file that includes attack types the training file doesn't have, and that's the real challenge.

On that file, the tuned decision tree got **78.6% accuracy and 0.587 macro F1**. It handles DoS well, but it misses most of the R2L attacks (12% recall) and usually calls them normal. That's the part I'd work on next.

Here's the same decision tree on both. Each row is the real class, and each column is what the model said:

| Held-out rows | Official test file |
| --- | --- |
| <img src="images/confusion-matrix-heldout.png" alt="Held-out rows, correct predictions: DoS 100.0%, Normal 99.8%, Probe 99.5%, R2L 97.5%, U2R 90.0%"> | <img src="images/confusion-matrix-official.png" alt="Official test file, correct predictions: DoS 83.4%, Normal 97.0%, Probe 70.8%, R2L 12.0%, U2R 19.4%"> |

## Run it

1. Download [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) and put `KDDTrain+.csv` and `KDDTest+.csv` next to the notebook. If you have the `.txt` versions, rename them to `.csv`
2. Install the packages:

   ```bash
   pip install notebook pandas numpy scipy matplotlib seaborn scikit-learn imbalanced-learn xgboost
   ```

3. Open `KDDIntrusionDetection.ipynb` and run the cells in order. The grid searches can take a while
