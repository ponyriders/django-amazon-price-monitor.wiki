see [issue #27](https://github.com/ponyriders/django-amazon-price-monitor/issues/27)

## Links

* [Amazon API Reference](http://docs.aws.amazon.com/AWSECommerceService/latest/DG/CHAP_ApiReference.html)
* [Bottlenose](https://github.com/lionheart/bottlenose)

## ToDos

* **IN_PROGRESS** Rebuild synchronization lifecycle
    * _DONE_ synchronize single product (upon creation)
    * **IN_PROGRESS** periodical synchronization
* _DONE_ use bottlenose for fetching product information
    * use [Caching](https://github.com/lionheart/bottlenose#caching)
        * not necessary for now
    * use [ErrorHandling](https://github.com/lionheart/bottlenose#error-handling)
* _DONE_ reshape models to necessary properties - the fields are now
    * asin
    * title
    * isbn
    * eisbn
    * binding
    * date_publication
    * date_release
    * audience_rating
    * large_image_url
    * medium_image_url
    * small_image_url
    * tiny_image_url
    * offer_url
* _DONE_ remove python-amazon-simple-product-api