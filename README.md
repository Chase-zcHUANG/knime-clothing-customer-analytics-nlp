# knime-clothing-customer-analytics-nlp
Data analytics and NLP on women's online clothing shopping data, built with KNIME. This project analyzes women's e-commerce clothing reviews to understand customer dissatisfaction and predict whether a customer will recommend a product. The main focus is the NLP workflow used to transform unstructured review text into sentiment, classification, and topic features.
## NLP workflow

The text-processing pipeline includes:

1. **Text cleaning** - converts text to a consistent case, removes punctuation, numbers, and stop words, and applies Snowball stemming.
2. **Sentiment analysis** - uses the VADER lexicon to compare the emotional tone of reviews with star ratings and recommendation labels.
3. **Feature engineering** - converts reviews into bags of words and TF-IDF document vectors.
4. **Text classification** - trains decision trees to predict `Recommended IND` from review text.
5. **Topic discovery** - applies LDA topic modelling and k-means clustering to identify common themes and their frequency across reviews.

## Dataset

The project uses the [Women's E-Commerce Clothing Reviews dataset](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews), containing 23,486 reviews with review text, ratings, recommendation labels, customer age, and product categories.

After removing incomplete, sparse and conflicting records, 19,301 reviews remain for analysis.

## Classification results

The data are imbalanced: approximately 82.5% of reviews recommend the product. The project therefore compares decision trees trained on the original and undersampled data.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Original decision tree | 0.822 | 0.474 | 0.486 | 0.480 |
| Undersampled decision tree | 0.748 | 0.589 | 0.565 | 0.577 |

Precision, recall, and F1 treat **not recommended** as the positive class. Undersampling improves the detection of negative recommendations but reduces overall accuracy.

## Main findings

- Review text reveals information that star ratings can miss, particularly about fit, sizing, quality, and returns.
- TF-IDF features allow review text to predict recommendation behavior, although class imbalance remains a challenge.
- LDA and k-means reveal recurring themes for further review analysis.

## Running the workflow

1. Install [KNIME Analytics Platform](https://www.knime.com/downloads) with the Textprocessing extensions.
2. Download `Womens Clothing E-Commerce Reviews.csv` from Kaggle.
3. Import `clothing.knwf` into KNIME.
4. Update the three CSV Reader paths and the optional Excel Writer path.
5. Execute the workflow and open the scorer, decision-tree, topic, and heatmap views.

The workflow was created with KNIME 5.12. For GitHub.
