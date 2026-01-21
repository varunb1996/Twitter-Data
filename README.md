TWITTER SENTIMENT ANALYSIS

This project addresses a Natural Language Processing (NLP) problem, where sentiment analysis is performed by classifying tweets as either positive or negative. The task leverages machine learning models alongside techniques such as text mining, text analysis, data analysis, and data visualization to derive meaningful insights from the data.


PROBLEM STATEMENT

Before analyzing the dataset, it is essential to clearly define the objective.

The goal of this task is to detect hate speech in tweets. For simplicity, a tweet is considered to contain hate speech if it expresses racist or sexist sentiment. Thus, the task involves classifying tweets as either racist/sexist or non-racist/non-sexist.

Formally, the dataset consists of tweets with associated labels:

Label ‘1’ → the tweet contains racist or sexist content

Label ‘0’ → the tweet does not contain racist or sexist content

The objective is to build a model that can accurately predict these labels for the test dataset.

The chosen evaluation metric for this problem is the F1-Score, which balances precision and recall.


PRE-PROCESSING AND CLEANING

Searching for a document in a cluttered office is far more difficult than in an organized one where everything is in its proper place. Data cleaning follows the same principle: when data is structured and orderly, it becomes much easier to locate relevant information.

Text preprocessing is a critical step in preparing raw text for analysis. It ensures that the data is clean and consistent, making it suitable for tasks such as information extraction and the application of machine learning algorithms. Skipping this step increases the risk of working with noisy or inconsistent data.

The objective of preprocessing is to remove elements that add little value to sentiment detection, such as punctuation, special characters, numbers, and terms with minimal contextual importance.

In later stages, numeric features will be extracted from the Twitter dataset. This feature space is built from all unique words in the corpus. Effective preprocessing directly improves the quality of this feature space, leading to more accurate and reliable sentiment analysis.


STORY GENERATION AND VISUALIZATION FROM TWEETS

In this section, the focus is on exploring the cleaned tweet text. Data exploration and visualization—whether applied to text or other forms of data—are essential steps for uncovering meaningful insights. While this tutorial outlines specific methods, it is encouraged to go beyond them and investigate the data as extensively as possible.

Before beginning the exploration, it is important to frame relevant questions about the dataset. Examples include:

What are the most frequently occurring words in the entire dataset?

What are the most common words in negative tweets versus positive tweets?

How many hashtags appear in each tweet?

Which trends are present across the dataset?

Which trends are specific to each sentiment category?

Do these trends align with the sentiment labels?

