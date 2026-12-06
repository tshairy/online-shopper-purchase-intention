# Online Shopper Purchase Intention

**Which website sessions will end in a purchase?**

Only about 1 in 6 online shopping sessions ends in a sale. If a retailer can tell early which visitors are likely to buy, it can spend its discounts, retargeting and live-chat time on the sessions that matter, instead of on everyone.

This project predicts purchase intent from browsing behaviour across **12,330 sessions** from the UCI *Online Shoppers Purchasing Intention* dataset.

## Results

Six models were compared on a held-out test set. Because buyers are the minority class (15.5%), accuracy alone is misleading, so models were judged on **F1, recall and ROC AUC**.

| Model | Accuracy | F1 | Recall | ROC AUC |
|---|---|---|---|---|
| **XGBoost** | **0.895** | **0.641** | 0.606 | 0.924 |
| Random Forest | 0.894 | 0.602 | 0.520 | **0.929** |
| Logistic Regression | 0.794 | 0.539 | **0.782** | 0.883 |
| Support Vector Machine | 0.807 | 0.549 | 0.761 | 0.873 |
| Decision Tree | 0.863 | 0.556 | 0.556 | 0.737 |
| K-Nearest Neighbors | 0.846 | 0.319 | 0.234 | 0.703 |

**Takeaways**

- **XGBoost is the best all-rounder** (F1 0.64, ROC AUC 0.92): the model to use when every flagged session costs something, like a discount.
- **Logistic Regression catches the most buyers** (78% recall) at the cost of more false alarms: the better choice when a missed buyer costs more than a wasted nudge, like a free-shipping banner.
- The choice of model is a business decision about the cost of a false positive versus a missed sale, not just a leaderboard.

## Approach

1. **Exploratory analysis**: class imbalance, skewed duration features, and how page value, bounce and exit rates separate buyers from browsers
2. **Preprocessing**: one-hot encoding for month, visitor type and weekend; scaling for distance-based models
3. **Modeling**: Logistic Regression, KNN, Decision Tree, Random Forest, SVM and XGBoost, evaluated on the same split
4. **Evaluation**: F1, recall and ROC AUC on the minority class, plus confusion matrices

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/purchase_intention.ipynb
```

The notebook downloads the dataset with `ucimlrepo`, so there is nothing to set up manually.

**Data:** Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset*. UCI Machine Learning Repository.

---

[Tasnim Shairy](https://github.com/tshairy) · Python · pandas · scikit-learn · XGBoost · [Write-up on Medium](https://medium.com/@tas.sh12)
