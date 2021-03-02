_**Topic modeling**_ -> It is a machine learning technique that automatically analyzes text data to determine cluster words for a set of documents. This is known as ‘unsupervised’ machine learning because it doesn’t require a predefined list of tags or training data that’s been previously classified by humans. Topic models provide a simple way to analyze large volumes of unlabeled text. A "topic" consists of a cluster of words that frequently occur together. 

_**Latent Dirichlet allocation**_ (LDA) is the most common and popular technique currently in use for topic modeling.

To perform LDA, first will clean the text (Remove the punctuations, Convert to Lower case, Removing Stop words), Stemming, Tokenization then creating Document matrix. 

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/3.png)
![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/4.png)
![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/5.png)

Once we are done with that, we will create an LDA model using those and some LDA hyperparameters. 

_**Hyperparameters**_ -> The default parameter for the LdaModel is chunksize=2000, passes=1, update_every=1. In this assignment, I have considered the below parameters to create LDA.
1. **Chunksize** - Number of documents to load into memory at a time and process it.
2. **Decay** - It is a parameter that controls the learning rate. The value should be set between (0.5, 1.0] to guarantee asymptotic convergence.
3. **Iterations** - Maximum number of iterations through the corpus when inferring the topic distribution of a corpus.

In general, a chunksize of 100k and update_every set to 1 is equivalent to a chunksize of 50k and update_every set to 2. The primary difference is that we will save some memory using the smaller chunksize, but we will be doing multiple loading/processing steps prior to moving onto the maximization step. Passes are not related to chunksize or update_every. Passes are the number of times we want to go through the entire corpus. Below are a few examples of different combinations of the 3 parameters and the number of online training updates which will occur while training LDA.

* chunksize = 100k, update_every=1, corpus = 1M docs, passes =1 : 10 updates total
* chunksize = 50k, update_every=2, corpus = 1M docs, passes =1 : 10 updates total
* chunksize = 100k, update_every=1, corpus = 1M docs, passes =2 : 20 updates total
* chunksize = 100k, update_every=1, corpus = 1M docs, passes =4 : 40 updates total

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/LDA.png)

The output of the LDA

Now printing the topics and their composition
This output shows the Topic-Words matrix for the 5 topics created and the 5 words within each topic

(0, '0.030*"great" + 0.019*"love" + 0.016*"tablet" + 0.014*"read" + 0.012*"amazon"')

(1, '0.028*"love" + 0.027*"tablet" + 0.017*"great" + 0.014*"one" + 0.013*"amazon"')

(2, '0.033*"tablet" + 0.019*"kindl" + 0.019*"love" + 0.018*"great" + 0.012*"bought"')

(3, '0.021*"love" + 0.019*"tablet" + 0.014*"great" + 0.014*"work" + 0.013*"kindl"')

(4, '0.029*"great" + 0.020*"tablet" + 0.019*"love" + 0.015*"kindl" + 0.013*"one"')

It means the top 5 keywords that contribute to the first review are: ‘great’, ‘love’, ‘tablet’, ‘read’, ‘amazon’. The weight of ‘great’ on review is 0.030. The weights reflect how important a keyword is to that topic. By that, we can easily say the user satisfied with the quality of the product.

_**The method used to fit the LDA model is a randomized algorithm, which means that it involves steps that are random. Because of these random steps, the algorithm will be expected to yield slightly different output for different runs on the same data.**_

Once done with the LDA representation, we are calculating the coherence. It varies based on the input values of the hyperparameters.

_**Coherence**_ -> A set of statements or facts is said to be coherent, if they support each other. Thus, a coherent fact set can be interpreted in a context that covers all or most of the facts. 

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Coherence.png)

I have observed the below things while modifying the hyperparameters. 
1. If the Chunksize is growing, the coherence value is reducing (Most of the cases).
2. If the Decay value increases, the coherence value is decreasing (Most of the cases).

_**The Coherence score is more, the generated LDA model is a much better one.**_ 

In these three parameters, we can't say which one is best because all depend on each other. If we change chunksize and iterations, then there won't be much difference in the coherence (almost similler).

_**pyLDAvis visualization**_ -> pyLDAvis is designed to help users interpret the topics in a topic model that has been fit to a corpus of text data. The package extracts information from a fitted LDA topic model to inform an interactive web-based visualization.

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/5.png)

Each bubble on the left-hand side plot represents a topic. The larger the bubble, the more prevalent is that topic. A good topic model will have fairly big, non-overlapping bubbles scattered throughout the chart instead of being clustered in one quadrant. A model with too many topics will typically have many overlaps, small-sized bubbles clustered in one region of the chart.

### pyLDAvis for all the observations:

**Case1: Chunksize = 3000, Iterations = 3, Decay = 0.5**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/1.png)

**Case2: Chunksize = 10000, Iterations = 4, Decay = 0.6**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/2.png)

**Case3: Chunksize = 20000, Iterations = 2, Decay = 0.9**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/3.png)

**Case4: Chunksize = 25000, Iterations = 1, Decay = 0.8**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/4.png)

**Case5: Chunksize =  30000, Iterations = 2, Decay = 0.5**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/5.png)

**Case6: Chunksize = 40000, Iterations = 3, Decay = 0.6**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/6.png)

**Case7: Chunksize = 50000, Iterations = 1, Decay = 0.7**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/7.png)

**Case8: Chunksize = 60000, Iterations = 3, Decay = 0.8**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/8.png)

**Case9: Chunksize = 90000, Iterations = 4, Decay = 0.9**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/9.png)

**Case10: Chunksize = 80000, Iterations = 2, Decay = 0.5**

![](https://github.com/Nithin46/KDM_ICP6/blob/main/Documents/Visualization/10.png)

[**Google Colaboration**](https://colab.research.google.com/drive/1xh8fohDkW-h_ev9rOd26dJk9sRjviJnO#scrollTo=dt8-yalchkPh)

[**Github**](https://github.com/Nithin46/KDM_ICP6)

[**Youtube Video**](https://youtu.be/QCf5ESbyKhU)