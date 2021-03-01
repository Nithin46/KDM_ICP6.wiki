Topic modeling is a technique for taking some unstructured text and automatically extracting its common themes, it is a great way to get a bird's eye view on a large text collection.


LDA Representation -> (0, '0.032*"great" + 0.018*"tablet" + 0.017*"love" + 0.012*"kindl" + 0.012*"purchas"')

It means the top 5 keywords that contribute to this topic are: ‘great’, ‘tablet’, ‘love’.. and so on. and the weight of ‘great’ on review 2 is 0.032. The weights reflect how important a keyword is to that topic. By that, we can easily say the user satisfied with the quality of the product.


Diagram -> 
Each bubble on the left-hand side plot represents a topic. The larger the bubble, the more prevalent is that topic. A good topic model will have fairly big, non-overlapping bubbles scattered throughout the chart instead of being clustered in one quadrant. A model with too many topics will typically have many overlaps, small-sized bubbles clustered in one region of the chart