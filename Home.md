# **Tổng quan về AngularJS**

## Giới thiệu

Để dùng được Angular phải sử dụng bộ thư viện của AngularJS.

Bộ thư viện của Angular :
[https://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular.min.js] (https://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular.min.js)

```javascript
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular.min.js"></script>
<body>

<div ng-app="">
 	<p>Name: <input type="text" ng-model="name"></p>
 	<p ng-bind="name"></p>
</div>

</body>
</html>
```

## Biểu thức, Module, Directives, Model, Data Binding, Controller của Angular

###1. Biểu thức

Biểu thức của Angular được viết trong dấu ngoặc kép : {{ **biểu thức** }}

Hoặc cũng có thể được viết trong directive : {{ ng-bind=**biểu thức** }} Angular sẽ giải quyết những tham số đó và trả về tại nơi mà tham số đó được viết.

```javascript 
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="">
 	<p>My first expression: {{ 5 + 5 }}</p>
</div>

</body>
</html>
```

###2. Module

**Tạo module**

Một module đã được tạo bởi hàm của AngularJS **angular.module**

```javascript
<div ng-app="myApp">...</div>

<script>

var app = angular.module("myApp", []); 

</script>
```

