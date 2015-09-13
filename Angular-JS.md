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

### Modules, Angular's module pattern, where application components live



### Controllers, application behavior
```
myStore = app.controller('MyStore', function() {
  this.products = products;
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
 - filters the output of expressions for formating, `{{product.price | currency}}`...`{{ data* | filter:options }}`
 - date - `{{'12341515123123' | date: 'MM/dd/yyyy'}}`
 - uppercase - `{{'foobar' | uppercase}}`
 - limitTo - `{{'Long Title' | limitTo: 5}}` ... `{{'production in store.products' | limitTo:3}}`
 - orderBy - `{{'product in store.products' | orderBy:'-price'}}`

