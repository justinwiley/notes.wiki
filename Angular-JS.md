# Angular Notes

### Directives, HTML annotations that trigger javascript behaviours

 - ng-app - creates new angular application
 - ng-controller - ng-controller='StoreController as store'
 - ng-show, ng-hide - only show element if value is true, converse for hide `<div 
 - ng-repeat, `<div ng-repeat='product in store.products' class='product'>`
 - ng-src, pull in images, external files after browser load ... `<img ng-src='images/{{filename}} \>` or `<img ng-src='product.images[0]' />`
 - ng-init, add initial state to something in current scope ... `<section ng-init='tab=1">`.  Prefer init in controller wherever possible.
 - ng-class, conditionally assign css class ... `<li ng-class="{ active:tab === 1 }">`
 - ng-click, change state on click ... `<a href ng-click="tab = 3">Reviews</a>`
 - ng-model, binds html element to data structure, like a select box linked to a javascript object.  ng-options is where you provide data and options

```
<select ng-model="review.stars" class="form-control" ng-options="stars for stars in [5,4,3,2,1]" title="Stars>
  <option value="">Rate this product</option>
</select>

<textarea ng-model="review.body" class="form-control" placeholder="Write a short review of the product..." title="Review"></textarea>
```
 - ng-submit, call function when form is submitted.  Can combine with $valid to allow optional submission

```
<form name='reviewForm' ng-controller='ReviewController as reviewCtrl"
  ng-submit="reviewForm.$valid && reviewCtrl.addReview(product)" novalidate>
```

 - novalidate, disable browsers default form validation

### Modules, Angular's module pattern, where application components live



### Controllers, application behavior
```
myStore = app.controller('MyStore', function() {
  this.products = products;
  this.currentProduct = 0;
  this.setProduct = function(newProduct) {
    this.currentProduct = newProduct;
  };
});

var products = [
  {
    name: 'snakeoil',
    price: 50000
  }
];
```

### Expressions, conditional display of data...when you cant use directives

 - `<h3>{{product.name}}</h3>`

### Filters
 - filters the output of expressions for formating `{{product.price | currency}}`...`{{ data* | filter:options }}`
 - date - `{{'12341515123123' | date: 'MM/dd/yyyy'}}`
 - uppercase - `{{'foobar' | uppercase}}`
 - limitTo - `{{'Long Title' | limitTo: 5}}` ... `{{'production in store.products' | limitTo:3}}`
 - orderBy - `{{'product in store.products' | orderBy:'-price'}}`
 - json - `{{review | json}}`

