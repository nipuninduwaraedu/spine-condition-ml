# Spine Condition Classifier 🦴

This is my **first machine learning project**. It uses 6 body measurements to predict whether a person's spine is normal or has one of two conditions.

## What does it predict?

| Result | Simple meaning |
|---|---|
| **Normal** | No spine condition found |
| **Hernia** | A soft disk between the spine bones is pushed out of place |
| **Spondylolisthesis** | One spine bone has slipped forward over the bone below it |

Choosing between groups like this is called **classification**.

## The data

I used the free [Vertebral Column dataset](https://doi.org/10.24432/C5K89B) from the UCI Machine Learning Repository.

- **310 patients:** 150 spondylolisthesis, 100 normal, 60 hernia
- **No missing values**
- **6 measurements** of the pelvis and lower spine:
  - Pelvic incidence
  - Pelvic tilt
  - Lumbar lordosis angle (the curve of the lower back)
  - Sacral slope
  - Pelvic radius
  - Degree of spondylolisthesis (how far the bone has slipped)

## How it works

1. **Load the data.**
2. **Split the patients.** The model learns from 80% (248 patients). The other 20% (62 patients) are hidden for the final test.
3. **Compare algorithms** using only the 80%:
   - **Logistic regression** gives each condition a score and picks the highest.
   - **KNN** finds the most similar patients and lets them vote.
   - **Random forest** builds many decision trees and combines their answers.
4. **Do the final test.** I tested the random forest on the 62 hidden patients.

## Results

The random forest was correct for **51 of 62 patients (82% accuracy)**. Always guessing the biggest group would get only about 48%.

| Condition | Patients tested | Correctly found | Recall | Precision | F1-score |
|---|---|---|---|---|---|
| Spondylolisthesis | 30 | 29 | 0.97 | 0.91 | 0.94 |
| Normal | 20 | 14 | 0.70 | 0.78 | 0.74 |
| Hernia | 12 | 8 | 0.67 | 0.67 | 0.67 |

**What these words mean**

- **Recall:** of the patients who really have a condition, how many did the model find?
- **Precision:** when the model names a condition, how often is it right?
- **F1-score:** one number that combines recall and precision.

**What the results show**

- The model is very good at finding spondylolisthesis. It missed only 1 of 30 patients.
- Hernia is the hardest. The model missed 4 of 12 patients. One possible reason is that hernia has the fewest examples to learn from.

## How to run it

1. Open the `.ipynb` notebook in [Google Colab](https://colab.research.google.com).
2. Click **Runtime → Run all**.

**Tools used:** Python, pandas, scikit-learn, matplotlib, ucimlrepo

## What I learned

- Always test a model on data it has never seen.
- Accuracy alone is not enough. 82% sounds good, but it hides the weaker hernia result.
- Compare a model with simple guessing to see if it is really useful.

## Limits

- The dataset is small, and only 12 hernia patients were in the final test, so the scores could change with different patients.
- ⚠️ **This is a learning project. Do not use it for real medical diagnosis.**

## Next steps

- Try to find more of the hernia patients
- Check which measurements matter most
- Test the model on more data

## Credit

Barreto, G. & Neto, A. *Vertebral Column* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K89B. Licensed under CC BY 4.0.
