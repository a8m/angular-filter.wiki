##withFilter<br/>
**Question:** how to filter (key, value) with ng-repeat ?<br/>
**See:** [issue #29](https://github.com/a8m/angular-filter/issues/29) or [stackoverflow question](http://stackoverflow.com/questions/14788652/how-to-filter-key-value-with-ng-repeat-in-angularjs)<br/>
```js
angular.module('app', ['angular.filter'])
  .controller('MainCtrl', function($scope) {
  //your example data
  $scope.items = { 
    'A2F0C7':{ secId:'12345', pos:'a20' },
    'C8B3D1':{ pos:'b10' }
  };
  //more advantage example
  $scope.nestedItems = { 
    'A2F0C7':{
      details: { secId:'12345', pos:'a20' }
    },
    'C8B3D1':{
      details: { pos:'a20' }
    },
    'F5B3R1': { secId:'12345', pos:'a20' }
  };
});
```
```html
 <b>Example1:</b>
  <p ng-repeat="item in items | toArray: true | pick: 'secId'">
    {{ item.$key }}, {{ item }}
  </p>

  <b>Example2:</b>
  <p ng-repeat="item in nestedItems | toArray: true | pick: 'secId || details.secId'">
    {{ item.$key }}, {{ item }}
  </p> 
```