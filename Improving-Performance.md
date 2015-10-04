Since after researching the jml library, from it's documentation, we was found out that it has been completely replaced with LAML library, which is 3 times faster, to improve preformance we replaced JML library with LAML.
With nmf library we got the following results for product with 20 093 customer reviews concerning time needed to perform: 

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/cmdimage1.PNG)

When it was switched to laml library the results concerning performance improved:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/cmdimage2.PNG)

But results we got we really strange:

![](https://github.com/jelicatus/TopicsFromBestBuyReviews/blob/master/bestbuytopicreviews/resources/public/img/laml-strange.PNG)

Which doesn't make any sense, so we switched back to jml library.

For measuring performance we used (criterium library)[https://github.com/hugoduncan/criterium] . The results we got were the following: 

## products.clj

### searchforproducts function

*INSERT IMAGE*

## reviews.clj

### tf-idf function

*INSERT IMAGE*

### remove-words-from-sentence function

*INSERT IMAGE*

### get-reviews function

*INSERT IMAGE*

