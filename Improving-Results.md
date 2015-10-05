The results that were got were not satisfactory in terms that the words that were got for each topic did not clearly show what the topics was really about. That could possibly be the case because the standard random initialization of NMF does not guarantee a unique factorization, and interpretability of topics. That is why in the blog post (on which example this project was built), the authors used the initialization with ‘nndsvd’, which stands for Nonnegative Double Singular Value Decomposition (Boutsidis & Gallopoulos, 2008). This initialization chooses initial k factors based on positive components of the first k dimensions of SVD, and makes the factorization deterministic. Unfortunately, the jml java library, which was used in TopicsFromBestBuyReviews app to perform NMF does not support initialization with ‘nndsvd'. It's standard initialization is with K-Means and that one was used. Later, after researching the jml library, from it's documentation, it was found out that it has been completely replaced with [LAML library](https://sites.google.com/site/qianmingjie/home/toolkits/laml), which is 3 times faster and when it comes to bettering performances of this app, this will certainly be taken into account.

For now, the results are, for example for Leather Folio Case for Apple® iPhone®, the following:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/image1.PNG)

From this picture, it was clear that more stop words need to be added to the current set of stop words, because words like "maybe" are not supposed to show up in the topics. Also, in the blog post, on which app was based on, the authors had a lot more reviews to examine that in this case, so to better the result only products that have more than 300 reviews will be shown.

After firstly expanding the set of stop words, which initially contained 496 word was expanded to contain 665 words. It's influence on results was the following:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/image2.PNG)

As you can see, the results did not significantly improve (everything seems to be almost the same).

After changing search parameters to return only products with 300+ reviews, we chose Apple - $10 iTunes Gift Cards (3-Pack) which has 20 093 customer reviews and the result was the following:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/image3.PNG)

As you can see, the results significantly improved. You can see clearly that the first topic (cloud) is about the product being the perfect gift for family members, second topic is about paying, while third and especially fourth topic are still vague. We could day that the third one is about ITunes and apple store and that the forth one is about gift cards and impressions about them, but it is still not so clear.

That is why it was decided to increase number of words shown per topic, and instead of 15, we will show 20 words per topic hoping that it will give us more clue about the topics that were not so obvious. After doing this, the results were the following: 

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/image4.PNG)

The results did not improve much and maybe they even got worse and it is probably because the coefficients that indicate word relevance for the topic for additional words were small. Having in mind all that, it was decided to keep 15 words per topics as optimal number of words.

The next thing we tried to improve more, now good, results is to play with number of clusters since our documents corpus is not that big. We lowered the number of clusters from 4 to 3 and we got the following results: 

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/image5.PNG)

The results that we got had almost the same quality as when using 4 clusters. After this we tried increasing number of clusters to 6 to see what will happen. We got the following results:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/image6.PNG)

The results got worse, so it was decided to keep 4 clusters as optimal number of clusters.

## Conclusion

As this analysis showed - results will be better with greater number of reviews (preferably more than 10000 reviews). 