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
 - ng-include, pull in a template.  `<h3 ng-include="'product.html'"></h3>` for known file, ng-include="product" if variable
 - ng-model, binds html element to data structure, like a select box linked to a javascript object.  ng-options is where you provide data and options

```html
<select ng-model="review.stars" class="form-control" ng-options="stars for stars in [5,4,3,2,1]" title="Stars>
  <option value="">Rate this product</option>
</select>

<textarea ng-model="review.body" class="form-control" placeholder="Write a short review of the product..." title="Review"></textarea>
```
#### Validations

Angular has built in validation for common fields:

email `<input type="email"`
url `<input type="url"`
numbers `<input type="number" name="quantity" min=1 max=10`

 - ng-submit, call function when form is submitted.  Can combine with $valid to allow optional submission

```html
<form name='reviewForm' ng-controller='ReviewController as reviewCtrl"
  ng-submit="reviewForm.$valid && reviewCtrl.addReview(product)" novalidate>
```

 - novalidate, disable browsers default form validation

#### Custom Directives

Replace custom HTML tags and attributes with snippets

 - Element Template - good for UI widgets

```html
<!--dash in html, translates to camel case in javascript definition -->
<product-title></product-title>  <!-- dont use self closing tag! -->
```
```javascript
app.directive('productTitle', function() {
  // returns configuration for directive
  return {
    restrict: 'E',  // type of directive, e for element
    templateUrl: 'product-title.html'
  };
});
```
```html
<h3>
  {{product.name}}
  <em class="pull-right">${{product.price | currency}}</em>  
</h3>
```
 - Attribute directive - good for mixing behavior, like tooltips

`<h3 product-title></h3>`

### Modules, Angular's module pattern, where application components live

```javascript```
(function(){  //wrap in closure
 
  var app = app.module('SomeCamelCasedModuleName', ['anotherModuleThisOneDependsOn'] {
  });

  app.controller...

```

### Controllers, application behavior
```javascript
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

### Services

Services do various things:
- $http - communicate with server, serialize requests to json, responses to javascript objects

```javascript
$http({method: 'GET', url: '/products.json'});
//or
$http.get('/products.json', {apiKey: 'mykey'});

//returns promise with .success() or .error()
```

- $log - log to console

Angular has an interesting notion of Dependency Injection, for example when using services:

```javascript
app.controller('SomeController', ['$http', '$log', function($http, $log) {
  var store = this;
  store.products = [];
  $log('getting something');
  $http.get('something').success(function(data){
    store.products = data;
  });
}]);
```


