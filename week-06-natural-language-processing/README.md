# Week 6: Natural Language Processing (NLP)

## Overview
This week introduces **Natural Language Processing** — the branch of machine learning that enables computers to understand and process human language. The focus is on transforming raw text into numerical features that machine learning models can learn from, covering the bag-of-words model, n-grams, and the powerful `CountVectorizer` from scikit-learn.

## Topics Covered

1. **Text Preprocessing Pipeline**
   - URL removal using regular expressions (`re`)
   - Lowercasing for case normalisation
   - Punctuation stripping
   - Tokenisation with NLTK's `TreebankWordTokenizer`
   - Stop word removal (common words like "the", "is", "and")

2. **Bag-of-Words (BoW) Model**
   - Building word frequency dictionaries per document
   - Filtering rare words (frequency threshold)
   - Word distribution analysis
   - Manual BoW construction vs sklearn's `CountVectorizer`

3. **Statistical Hypothesis Testing on Text**
   - Chi-squared (χ²) test for word usage significance
   - Comparing introvert vs extrovert word preferences
   - Observed vs expected frequency analysis
   - Validated hypothesis: introverts use "I" more; extroverts use "you" more

4. **N-grams**
   - Unigrams (single words)
   - Bigrams (pairs of consecutive words)
   - Trigrams (triplets of consecutive words)
   - Why n-grams capture context that single words miss
   - Implementing n-grams with NLTK's `ngrams`

5. **CountVectorizer Tuning**
   - `stop_words` — removing common English words
   - `ngram_range` — controlling unigrams to n-grams
   - `max_df` — ignoring overly common terms
   - `min_df` — filtering rare terms
   - Converting text corpus to sparse feature matrix

## Notebooks

| Notebook | Description |
|----------|-------------|
| `Text_feature_extraction_Examples.ipynb` | Full NLP pipeline: preprocessing, BoW, chi-squared testing, n-grams, and CountVectorizer tuning on the MBTI dataset |
| `Natural_language_processing_Exercise.ipynb` | Applied NLP exercises |

## Real-World Dataset Applied

- **MBTI Personality Dataset**: 316,548 social media posts from 16 personality types
  - Cleaned URLs, punctuation, and stop words
  - Applied chi-squared testing to validate personality-based word usage patterns
  - Vocabulary size: ~8.2 million total word occurrences, 81,268 unique words (appearing once)
  - After frequency filtering (>10 occurrences): 18,193 meaningful words — covering 97.5% of all word tokens

## Key Insight: Chi-Squared Hypothesis Test

```
Hypothesis: Introverts use "I" more than extroverts.
Result: CONFIRMED — "I" ranks in the top 10 words with highest χ² deviation
        for introvert personality types.

Hypothesis: Extroverts use "you" more than introverts.
Result: CONFIRMED — "you" among top chi-squared deviating words for extroverts.
```

## Key Learnings

- Raw text is **useless to ML models** until converted to numbers — preprocessing is everything
- The **bag-of-words** approach loses word order but is fast and surprisingly effective
- **Rare words add noise** — filtering words below a frequency threshold improves model quality
- **N-grams** preserve local word context that unigrams miss (e.g. "not good" vs "good")
- `CountVectorizer` parameters matter greatly — tuning `min_df`, `max_df`, and `ngram_range` can significantly change model input quality
- **Chi-squared testing** gives rigorous statistical backing to text-based hypotheses

## Libraries Used

- `nltk` — tokenisation, stop words, n-grams
- `sklearn` — CountVectorizer, feature extraction
- `pandas`, `numpy` — data manipulation and chi-squared calculation
- `matplotlib`, `seaborn` — word frequency visualisations
- `re` — regular expressions for URL cleaning

---

Date: February 2026
