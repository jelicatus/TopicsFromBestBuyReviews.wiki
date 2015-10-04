Since after researching the jml library, from it's documentation, we was found out that it has been completely replaced with LAML library, which is 3 times faster, to improve preformance we replaced JML library with LAML.
With nmf library we got the following results concerning time needed to perform: 

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/cmdimage1.PNG)

When it was switched to laml library and for the same product the results concerning performance improved:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/cmdimage2.PNG)

But results we got we really strange:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/laml-strange.PNG)

Which doesn't make any sense, so we switched back to jml library.

For measuring performance we used [criterium library](https://github.com/hugoduncan/criterium). The results we got were the following: 

## products.clj

### searchforproducts function

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/cmdForProducts.PNG)

## reviews.clj

### tf-idf function

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/reviewsTfi-df.PNG)

### remove-words-from-sentence function

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/reviewRemoveForbiddenWords.PNG)

### get-reviews function

When it comes to get-reviews function, it was impossible to measure performance for it, because it takes too long (waited more than 1 hour and it was still not finished) for a product that has 81 reviews. First it was tried for a product that had 2041 reviews, but it was noticed it will take a while, but when it was seen that even for a product with significantly smaller number of reviews, we came to conclusion that it is useless trying.

We did improvements by making most of the functions return vectors instead of lazy sequences according to the book [Collective Intelligence] (http://shop.oreilly.com/product/9780596529321.do).
We also added one new thing to improve performance: we created embedded file storage which will store API responses for already called products and that also helped lowering the waiting time to see results after clicking the "Find out topics" button.
