_**Topic modeling**_ -> It is a machine learning technique that automatically analyzes text data to determine cluster words for a set of documents. This is known as ‘unsupervised’ machine learning because it doesn’t require a predefined list of tags or training data that’s been previously classified by humans. Topic models provide a simple way to analyze large volumes of unlabeled text. A "topic" consists of a cluster of words that frequently occur together. 

_**Latent Dirichlet allocation**_ (LDA) is the most common and popular technique currently in use for topic modeling.

_**Hyperparameters**_ -> The default parameter for the LdaModel is chunksize=2000, passes=1, update_every=1. In this assignment, I have considered the below parameters to create LDA.
1. **Chunksize** - Number of documents to load into memory at a time and process it.
2. **Decay** - A number between (0.5, 1] to weight what percentage of the previous lambda value is forgotten when each new document is examined. 
3. **Iterations** - Maximum number of iterations through the corpus when inferring the topic distribution of a corpus.

The output of the LDA looks like: (0, '0.032*"great" + 0.018*"tablet" + 0.017*"love" + 0.012*"kindl" + 0.012*"purchas"')
It means the top 5 keywords that contribute to this topic are: ‘great’, ‘tablet’, ‘love’.. and so on. and the weight of ‘great’ on review 2 is 0.032. The weights reflect how important a keyword is to that topic. By that, we can easily say the user satisfied with the quality of the product.

_**Coherence**_ -> A set of statements or facts is said to be coherent, if they support each other. Thus, a coherent fact set can be interpreted in a context that covers all or most of the facts.

Diagram -> 
Each bubble on the left-hand side plot represents a topic. The larger the bubble, the more prevalent is that topic. A good topic model will have fairly big, non-overlapping bubbles scattered throughout the chart instead of being clustered in one quadrant. A model with too many topics will typically have many overlaps, small-sized bubbles clustered in one region of the chart