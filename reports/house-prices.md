# House Prices | Ridge vs Gradient Boosting

[Open the public Kaggle Notebook](https://www.kaggle.com/code/mertkoyiit2003/house-prices-ridge-vs-gradient-boosting) · [View the code on GitHub](https://github.com/MertKocyigit/kaggle-house-prices) · [View the competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

The 300-tree model scored **0.12854 on Kaggle** on its first and only submission. On the 1,460 training homes, its five-fold log RMSE was **0.131382**, down 14.2% from the first Ridge model. The 1,459 competition test homes played no part in choosing the model.

## What changed the predictions?

| Run | Change | Pooled log RMSE | Folds improved |
| --- | --- | ---: | ---: |
| E0 | Geometric mean estimated on each training split | 0.399478 | — |
| E1 | Ridge regression | 0.153169 | 5 of 5 |
| E2 | Add log total floor area | 0.141715 | 4 of 5 |
| E3 | Add age at sale | 0.141769 | 2 of 5 |
| **E4** | **Replace Ridge with 300 boosted trees** | **0.131382** | **3 of 5** |
| E5a | Reduce E4 to 240 trees | 0.132039 | 1 of 5 |
| E5b | Increase E4 to 360 trees | 0.131687 | 3 of 5 |

The largest gain after fitting Ridge came from combining the basement and two above-ground floor areas. Adding age changed little. Boosting cut the second fold's error from 0.20980 to 0.16246, even though it lost ground on two other folds. Neither change in tree count reduced pooled error. Both E5 rows compare with E4.

## Where did the model struggle?

- In the lowest price quartile, the geometric mean prediction was 5.8% above the geometric mean sale price. In the top quartile it was 2.8% below.
- For 285 homes with a category seen fewer than ten times during fold training, log RMSE was 0.1981. For the remaining 1,175 homes it was 0.1092. Four of the five largest misses involved rare categories. All five were overestimates.
- The Edwards neighborhood had the largest error among neighborhoods, with 0.2355 log RMSE across 100 homes. This comparison alone cannot explain the difference.

## How to read the scores

The local run used five shuffled folds of 292 homes with seed 1729. Each model learned imputation, scaling and encodings using only the training split. The final comparison pooled each home's single held-out prediction. Model selection used these scores, so the local estimates may be optimistic.

The Kaggle score comes from a separate evaluation on the competition test homes. The returned submission file matched the original byte for byte. Lower log RMSE is better.

## Why a rerun can select 240 trees

E4 had the lowest pooled error in both environments. Our rule prefers fewer trees when the relative increase in error is strictly below 0.5%. The 240-tree model missed that cutoff by a tiny margin locally (0.500063% higher error). On a Kaggle rerun the gap was about 0.499%, so the same rule preferred 240 trees. Only the original 300-tree model received a leaderboard score.
