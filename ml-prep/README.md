# ML Prep :brain:

[← Back to main Interview Prep guide](../README.md)

## Table of Contents
- [Resources & Possible Topics](#resources--possible-topics)
- [Evaluation Metrics :dart:](#evaluation-metrics)
	- [Precision vs Recall](#precision-vs-recall)
- [Supervised Algorithms](#supervised-algorithms)
- [Unsupervised Algorithms](#unsupervised-algorithms)
- [Core ML Concepts](#core-ml-concepts)
- [NLP :writing_hand:](#nlp)
	- [Morphological Analysis](#morphological-analysis)

-----------------

## Resources & Possible Topics

<img align="right" width="100" height="100" src="https://media2.giphy.com/media/Uu5MHCPoCabaLUYUgE/200w.webp?cid=ecf05e47map8im7jvjhwyl4r0xfd6apx38pksmtcwy4aipjd&rid=200w.webp&ct=g">

[:world_map: An ML roadmap](https://whimsical.com/CA7f3ykvXpnJ9Az32vYXva)   
[Google ML crash course](https://developers.google.com/machine-learning/crash-course)  
[Fast AI deep learning course](https://course.fast.ai/)  
[:books: AIMA online book](https://aima.cs.berkeley.edu/)  

Possible Interview Topics:
> Statistical distributions  
> Probability simulation  
> String parsing and data manipulation  
> Numpy functions and matrices  
> Pandas data munging  
> A project walkthrough  

[100+ Data Science Interview Questions Edureka](https://www.edureka.co/blog/interview-questions/data-science-interview-questions/)  

## Evaluation metrics:
- Classification
	- Accuracy
	- Precision
	- Recall
	- Confusion matrix
	- F1 score
	- Mean average precision (MAP) - object detection
	- Jaccard index
- Regression
	- RMSE / RMSECV
	- MAE
	- R^2

### Precision vs recall
- Recall is the true positive rate (pos claims vs actual num of pos)- rate of fish caught in pond
- Precision is the positive predictive value - rate of correct predictions

**F1 Score:**  
	The harmonic mean of precision and recall: `2 * (Precision * Recall) / (Precision + Recall)` (1 best, 0 worst; penalizes large imbalances between precision and recall)

## Supervised Algorithms:
- Linear Regression
- Logistic Regression
- k-Nearest Neighbors
- Support Vector Machines (SVM)
- Decision Trees and Random Forest
- AdaBoost and Gradient boosting
	- XGBoost
	- CatBoost
	- LightGBM
- Neural Networks
	- Convolutional
	- Recurrent (RNN)
	- Transformer

## Unsupervised Algorithms:
- Clustering (K-Means)
- Visualization and dimensionality reduction
	- PCA
	- Autoencoders
	- t-Distributed Stochastic Neighbor Embedding(t-SNE)
- Anomaly Detection
	- Autoencoder
	- One-class classification

## Core ML Concepts

What is the difference between supervised vs unsupervised machine learning?

What is the difference between **discriminative** and **generative** models?
- **Discriminative**
	- Learn decision boundaries (ex: svm, regressions)
- **Generative**
	- Learn distributions (ex: naive bayes)

**Bias–Variance Tradeoff:**  
`Total Error = Bias² + Variance + Irreducible Error`  
- **Bias** = error from overly simplistic model assumptions (how far average predictions are from actual values). High bias means underfitting.  
- **Variance** = sensitivity of model predictions to fluctuations in the training set (how much predictions vary across different training samples). High variance means overfitting.

How to deal with **underfitting**:
- Add features
- Decrease regularization term  
How to deal with **overfitting**:
- Reduce number of features
- Increase regularization term
- Dropout- randomly remove parts of your model
- Data Augmentation
- Batch  normalization

Regularization is a technique where we penalize the loss function for flexibility  
**L1 and L2 regularization:**  
L2 regularization (Ridge) penalizes the sum of squared weights, shrinking them smoothly across all features. L1 regularization (Lasso) penalizes the sum of absolute weights and promotes sparsity by driving unimportant feature weights all the way to **0** (effectively performing feature selection). L1 corresponds to a Laplacian prior on the weights, while L2 corresponds to a Gaussian prior.

Type 1 error is a false positive  
Type 2 error is a false negative  

**What is deep learning,** and how does it contrast with other machine learning algorithms?  
  	Deep learning is a subset of machine learning that uses multi-layer neural networks trained via backpropagation to automatically learn hierarchical feature representations from raw data (images, text, audio, etc.). Deep learning applies across supervised, unsupervised, self-supervised, and reinforcement learning—unlike traditional ML algorithms that typically rely on manual feature engineering.

**Convolutional Neural Network:**
  	a Deep Learning algorithm which can take in an input image, assign importance (learnable weights and biases) to various aspects/objects in the image and be able to differentiate one from the other.  
[A comprehensive guide to CNNs](https://towardsdatascience.com/convolutional-neural-networks-explained-9cc5188c4939/)

What cross-validation technique would you use on a time series dataset?  
  Time-based / forward-chaining cross-validation (expanding or rolling windows), rather than standard K-fold CV, because time series data is ordered chronologically and random splits would leak future data into past folds.  

What is the difference between **bagging** and **boosting**?  
https://quantdare.com/what-is-the-difference-between-bagging-and-boosting/
  
How would you build a data pipeline?  

How would you implement a recommendation system?  

#### Data Science Project Ideas
[Best Image ML competitions (video)](https://www.youtube.com/watch?v=1-myowrUhok&list=PLIin1ELTMmjYRmbQo_fYwU2vWtaK5CXxp&index=1)

-------------------------------------------

## NLP
> :open_book: NLP stands for [Natural Language Processing](https://en.wikipedia.org/wiki/Natural_language_processing), it pertains to the processing of large amounts of 'words' to extract information and insights.  
> Challenges in natural language processing frequently involve [speech recognition](https://en.wikipedia.org/wiki/Speech_recognition), [natural language understanding](https://en.wikipedia.org/wiki/Natural-language_understanding), and [natural language generation](https://en.wikipedia.org/wiki/Natural-language_generation).

Statistical: Part of Speech tagging, decision trees  
Neural Networks: word embeddings, NER, bert  

### Morphological analysis
[Lemmatization](https://en.wikipedia.org/wiki/Lemmatisation)  
The task of removing inflectional endings only and to return the base dictionary form of a word which is also known as a lemma. Lemmatization is another technique for reducing words to their normalized form. But in this case, the transformation actually uses a dictionary to map words to their actual form

[Morphological segmentation](https://en.wikipedia.org/wiki/Morphology_(linguistics))  
Separate words into individual morphemes and identify the class of the morphemes.

[Part-of-speech tagging](https://en.wikipedia.org/wiki/Part-of-speech_tagging)  
Given a sentence, determine the part of speech (POS) for each word. Many words, especially common ones, can serve as multiple parts of speech. For example, "book" can be a noun ("the book on the table") or verb ("to book a flight"); "set" can be a noun, verb or adjective; and "out" can be any of at least five different parts of speech.

[Stemming](https://en.wikipedia.org/wiki/Stemming)  
The process of reducing inflected (or sometimes derived) words to a base form (e.g., "close" will be the root for "closed", "closing", "close", "closer" etc.). Stemming yields similar results as lemmatization, but does so on grounds of rules, not a dictionary.

[Named entity recognition](https://en.wikipedia.org/wiki/Named_entity_recognition) (NER)  
Given a stream of text, determine which items in the text map to proper names, such as people or places, and what the type of each such name is (e.g. person, location, organization). Although capitalization can aid in recognizing named entities in languages such as English, this information cannot aid in determining the type of named entity, and in any case, is often inaccurate or insufficient. For example, the first letter of a sentence is also capitalized, and named entities often span several words, only some of which are capitalized. Furthermore, many other languages in non-Western scripts (e.g. Chinese or Arabic) do not have any capitalization at all, and even languages with capitalization may not consistently use it to distinguish names. For example, German capitalizes all nouns, regardless of whether they are names, and French and Spanish do not capitalize names that serve as adjectives.

[Sentiment analysis](https://en.wikipedia.org/wiki/Sentiment_analysis) (see also [Multimodal sentiment analysis](https://en.wikipedia.org/wiki/Multimodal_sentiment_analysis))  
Extract subjective information usually from a set of documents, often using online reviews to determine "polarity" about specific objects. It is especially useful for identifying trends of public opinion in social media, for marketing.

[BERT (Hugging Face docs)](https://huggingface.co/docs/transformers/model_doc/bert)

-----------------

[Link to top](#table-of-contents) | [← Back to main guide](../README.md)
