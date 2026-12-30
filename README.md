# H-M-Data-Mining
# Do Similar Descriptions Mean Bought Together?
Are products with similar descriptions more likely to be purchased together?

## Results
- Description similarity (TF-IDF) has only a weak link to co-purchase lift (Spearman rho = 0.18).
- Word2Vec trained on shopping baskets matched lift better (rho = 0.47), though this is partly expected because both use the same baskets.
- The strongest association rules were matching sets, such as same-color bikini tops and bottoms.
- Shorts and trousers read alike but are rarely bought together beyond chance (lift 0.95). Bikini tops and sarongs read differently but are (lift 6.6).

## Methods
Apriori, TF-IDF with cosine similarity, Word2Vec and Spearman correlation on about 2.9 million baskets from 2019.

## Data
H&M Personalized Fashion Recommendations: https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations
Download `articles`, `customers`
