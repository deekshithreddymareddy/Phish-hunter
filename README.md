# Phish Hunter

A machine-learning project that decides whether a web page is **phishing or legitimate by reading its HTML**, not
just its address. You paste a link into a small Streamlit app, the app downloads the page, measures 43 things about
its structure, and a trained classifier gives the verdict.

## How it works

1. **Collect.** `data.py` downloads pages from a list of links and turns each one into a row of numbers.
   Phishing links come from [PhishTank](https://phishtank.org) (`verified_online.csv`, 64,207 verified links) and
   legitimate sites from the [Tranco](https://tranco-list.eu) top-sites list (`tranco_list.csv`).
2. **Measure.** `features.py` holds 43 small functions over the parsed HTML (BeautifulSoup): whether the page has a
   password box, a form, an iframe or hidden elements, and counts of inputs, links, scripts, images, tables, text
   length and so on. `feature_extraction.py` joins them into one vector per page.
3. **Train and compare.** `machine_learning.py` trains seven scikit-learn classifiers and compares them with 5-fold
   cross-validation on accuracy, precision and recall.
4. **Use.** `app.py` is the Streamlit app: pick a model, enter a link, get the answer, and see the data and the
   comparison table.

## Data

| File | Rows | What it is |
| --- | --- | --- |
| `structured_data_legitimate.csv` | 16,061 | Features of pages from the Tranco list, label 0 |
| `structured_data_phishing.csv` | 10,524 | Features of pages from PhishTank, label 1 |

The training script drops the link column and then removes duplicate rows. Many phishing pages give exactly the same
numbers (dead or near-empty pages), so **15,053 unique rows remain: 14,720 legitimate and 333 phishing**. The classes
are therefore very unbalanced, and accuracy alone says little: calling every page legitimate would already be 97.8%
right while catching no phishing at all. Precision and recall on the phishing class are the numbers to read.

## Results

5-fold cross-validation on the 15,053 unique rows, from one run of `machine_learning.py`. The data is shuffled without
a fixed seed, so a new run moves these figures a little.

| Model | Accuracy | Precision (phishing) | Recall (phishing) |
| --- | --- | --- | --- |
| **Random Forest (60 trees)** | **99.0%** | **85.7%** | 67.0% |
| Decision Tree | 98.5% | 69.0% | 69.9% |
| AdaBoost | 97.8% | 53.8% | 9.5% |
| K-Nearest Neighbours | 97.8% | 50.6% | 16.5% |
| Linear SVM | 97.8% | not defined | 0.3% |
| Neural network (MLP) | 97.7% | not defined | 5.1% |
| Gaussian Naive Bayes | 53.4% | 4.1% | 89.8% |

"Not defined" means the model flagged no page at all in at least one fold.

What this shows:

- The tree models are the only ones that learn the phishing class. Random Forest is right about 6 times out of 7
  when it flags a page, and finds about two thirds of the phishing pages.
- The linear SVM, the neural network, AdaBoost and k-NN mostly fall back to "legitimate". The features are raw counts
  on very different scales and are not standardised, which hurts these models in particular.
- Naive Bayes goes the other way: it catches most phishing pages but flags nearly half of everything.

## Run it

You need Python 3.10 or newer.

```
pip install -r requirements.txt
streamlit run app.py
```

The models are trained when the app starts, which takes a minute or two. To see only the comparison, run
`python machine_learning.py`.

## Limits and next steps

- Only 333 distinct phishing examples are left after removing duplicates. Collecting more live phishing pages, and
  using class weights or resampling, would matter more than trying further models.
- The split is random. A split by time or by site would be a fairer test of pages the model has never seen.
- Features should be standardised before the SVM, the neural network and k-NN.
- The app treats a page that does not answer with HTTP 200 as possible phishing without running the model.
- Pages are fetched without certificate checks and with a 4-second limit, and the page's scripts are not run, so
  content loaded by JavaScript is not seen.
- Results are not saved: every start of the app retrains the models.

## Credits

Phishing links: [PhishTank](https://phishtank.org). Top-sites list: [Tranco](https://tranco-list.eu). The design
(features from the HTML structure, a scikit-learn comparison and a Streamlit front end) follows a common open
tutorial approach to content-based phishing detection.
