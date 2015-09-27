# Welcome to the TopicsFromBestBuyReviews wiki!

TopicsFromBestBuyReviews app is a student project based on the usage of Non­Negative Matrix Factorization in topic modelling, which is described in [this blog post](http://tech.opentable.com/2015/01/12/finding-key-themes-from-free-text-reviews/). Set of reviews for this app was taken from BestBuy website using BestBuy API.

On the first page, user types in the form the product for which he wants to find out topics mostly discussed in reviews, and after clicking the "Search for product" button, BestBuy API is called to retrieve all the product that contain in their longDescription section the key word user typed in the form and have more than 100 reviews, and those products and basic information about them are shown on the screen.

For each product that is shown on the screen, there is an option to find out topics from their reviews. After clicking the "Find out topics" button, BestBuy API is called to retrieve all the reviews for selected product and after this, reviews that were collected are transformed into form needed to perform NMF method and extract the topics. After this, NMF method is performed and 4 topics are shown in tag cloud (where the size of word indicates their relevance to the topic) with 15 words per topic.

Results:

The results that were got were not satisfactory in terms that the words that were got for each topic did not clearly show what the topics was really about. That could possibly be the case because the standard random initialization of NMF does not guarantee a unique factorization, and interpretability of topics. That is why in the blog post (on which example this project was built), the authors used the initialization with ‘nndsvd’, which stands for Nonnegative Double Singular Value Decomposition (Boutsidis & Gallopoulos, 2008). This initialization chooses initial k factors based on positive components of the first k dimensions of SVD, and makes the factorization deterministic.
Unfortunately, the jml java library, which was used in TopicsFromBestBuyReviews app to perform NMF does not support initialization with ‘nndsvd'. It's standard initialization is with K-Means and that one was used.
Later, after researching the jml library, from it's documentation, it was found out that it has been completely replaced with [LAML library](https://sites.google.com/site/qianmingjie/home/toolkits/laml) , which is 3 times faster and when it comes to bettering performances of this app, this will certainly be taken into account. 
 
For now, the results are, for example for Leather Folio Case for Apple® iPhone®, the following:

*INSERT IMAGE 1*

From this picture, it was clear that more stop words need to be added to the current set of stop words, because words like "maybe" are not supposed to show up in the topics. Also, in the blog post, on which app was based on, the authors had a lot more reviews to examine that in this case, so to better the result only products that have more than 300 reviews will be shown.

After firstly expanding the set of stop words, which initially contained 496 word was expanded to contain 665 words. It's influence on results was the following: 

*INSERT IMAGE 2*

As you can see, the results did not significantly improve (everything seems to be almost the same).

After changing search parameters to return only products with 300+ reviews, we choose Apple - $10 iTunes Gift Cards (3-Pack) and the result was the following: 

*INSERT IMAGE 3*

As you can see, the results significantly improved. You can see clearly that 