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

Biểu thức của Angular được viết trong dấu ngoặc kép : <code>{{ **biểu thức** }}</code>

Hoặc cũng có thể được viết trong directive : <code>ng-bind=**"biểu thức"**</code> Angular sẽ giải quyết những tham số đó và trả về tại nơi mà tham số đó được viết.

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

###3. Directives

Directives là thành phần mở rộng của HTML đã được Angular định nghĩa thêm có tiền tố là <code>**ng**</code>. <br>
 Và Angular cũng cho phép người dùng tự định nghĩa directive mà họ tạo.

<code>**ng-app**</code> directive dùng để khởi tạo ứng dụng AngularJS <br>
<code>**ng-init**</code> directive dùng để khỏi tạo dữ liệu ứng dụng <br>

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="" ng-init="firstName='John'">

<p>Input something in the input box:</p>
<p>Name: <input type="text" ng-model="firstName"></p>
<p>You wrote: {{ firstName }}</p>

</div>

</body>
</html>

```

### 4. Model
<code>**ng-model**</code> directive dùng để liên kết với các thẻ của HTML (input, select, textarea) để lấy dữ liệu và cũng có thể hiển thị dữ liệu từ ứng dụng <br>

```javascript 
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl">
Name: <input ng-model="name">
</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
    $scope.name = "John Doe";
});
</script>

<p>Use the ng-model directive to bind the value of the input field to a property made in the controller.</p>

</body>
</html>

```
**Two-Way Binding**

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>


<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
    $scope.firstname = "John";
    $scope.lastname = "Doe";    
});
</script>
<div ng-app="myApp" ng-controller="myCtrl">
    <input ng-model="firstname">
    <p ng-bind="lastname"></p>
</div>
</div>

</body>
</html>
```

### 5. Controller

Controller của AngularJS dùng để quản lý ứng dụng của AngularJS. <br>
Controller của AngularJS thường là những đối tượng Javascript và được tạo bởi một tiêu chuẩn của JavaScript.

<code>**ng-controller**</code> định nghĩa controller của ứng dụng.

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl">

First Name: <input type="text" ng-model="firstName"><br>
Last Name: <input type="text" ng-model="lastName"><br>
<br>
Full Name: {{firstName + " " + lastName}}

</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
    $scope.firstName = "John";
    $scope.lastName = "Doe";
});
</script>

</body>
</html>
```


## Scope

Scope là sự kết buộc giữa HTML(View) và JavaScript(Controller). Là một đối tượng với những phương thức và thuộc tính có sẵn , Scope có thể được dùng cho cả View và Controller


```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl">

<h1>{{carname}}</h1>

</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
    $scope.carname = "Volvo";
});
</script>
</body>
</html>
```

##Filters

AngularJS cung cấp bộ lọc để chuyển đổi dữ liệu :

<code>**currency**</code> Định dạng số qua dạng tiền tệ <br>
<code>**date**</code> Định dạng ngày thành một ngày cụ thể <br>
<code>**filter**</code> Tìm kiếm theo từng phần tử trong mảng <br>
<code>**json**</code> Định dạng một đối tượng vào một chuỗi JSON <br>
<code>**limitTo**</code> Giới hạn chuỗi/mảng vào một số quy định của các ký tự/ phần tử <br>
<code>**lowercase**</code> Định dạng chuỗi sang chữ thường <br>
<code>**number**</code> Định dạng số sang chuỗi <br>
<code>**orderBy**</code> Sắp xếp một mảng bằng một biểu thức <br>
<code>**uppercase**</code> Định dạng chuỗi sang chữ hoa <br>

**Ex: Uppercase**

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="personCtrl">

<p>The name is {{ lastName | uppercase }}</p>

</div>

<script>
angular.module('myApp', []).controller('personCtrl', function($scope) {
    $scope.firstName = "John",
    $scope.lastName = "Doe"
});
</script>

</body>
</html>
```


**Ex: Filter**

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="namesCtrl">

<p>Type a letter in the input field:</p>

<p><input type="text" ng-model="test"></p>

<ul>
  <li ng-repeat="x in names | filter:test">
    {{ x }}
  </li>
</ul>

</div>

<script>
angular.module('myApp', []).controller('namesCtrl', function($scope) {
    $scope.names = [
        'Jani',
        'Carl',
        'Margareth',
        'Hege',
        'Joe',
        'Gustav',
        'Birgit',
        'Mary',
        'Kai'
    ];
});
</script>

<p>The list will only consists of names matching the filter.</p>


</body>
</html>
``` 

##Services
AngularJS hỗ trợ người tự định nghĩa service của mình hoặc sử dụng những services đã được tích hợp sẵn.<br>
Trong Angular, Service là một hàm, hoặc là một đối tượng và có thể sử dụng cho ứng dụng của AngularJS.<br>
Có khoảng 30 service được tích hợp trong AngularJS. Một trong số đó là <code>**$location**</code>.

**Ex: $location service**

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl">
<p>The url of this page is:</p>
<h3>{{myUrl}}</h3>
</div>

<p>This example uses the built-in $location service to get the absolute url of the page.</p>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope, $location) {
    $scope.myUrl = $location.absUrl();
});
</script>

</body>
</html>

```
<code>$interval </code> cũng là một service của AngularJS và nó là một phiên bản của hàm <code>window.setInterval</code><br>

**Ex: $interval service**

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl"> 

<p>The time is:</p>

<h1>{{theTime}}</h1>

</div>

<p>The $interval service runs a function every specified millisecond.</p>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope, $interval) {
  $scope.theTime = new Date().toLocaleTimeString();
  $interval(function () {
      $scope.theTime = new Date().toLocaleTimeString();
  }, 1000);
});
</script>

</body>
</html>

```


##HTTP
$http là một dịch vụ của AngularJS đọc dữ liệu từ server <br>
$http sẽ gửi một yêu cầu đến server và trả về một phản hồi.

#Phương thức GET

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl"> 

API from SoundCloud <br>

<b>Version :</b> <span>{{soundcloud.version}}</span><br>
<b>Version :</b> <span>{{soundcloud_version}}</span><br>

</div>

<p>The $http service requests a page on the server, and the response is set as the value of the "myWelcome" variable.</p>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope, $http) {
  $http.get("http://soundcloud.com/oembed?url=http%3A//soundcloud.com/forss/flickermood&format=json")
  .then(function(success) {
      $scope.soundcloud= success.data;
      $scope.soundcloud_version = success.data.version;
  });
});
</script>

</body>
</html>
```

Một số phương thức của http : <br>
* $http.get(url, [config])
* $http.delete(url, [config])
* $http.head(url, [config])
* $http.patch(url, data, [config])
* $http.post(url, data, [config])
* $http.put(url, data, [config])
* $http.jsonp(url, [config])

Chú ý rằng, phương thức <code>$http.post()</code>, <code>$http.put()</code> và <code>$http.patch()</code> có tham số data chứa dữ liệu được gửi đến server. Các phương thức còn lại không thể có tham số <code>data</code>

#Phương thức POST

-- file .html

```javascript
<!DOCTYPE html>
<html>
<head>
	<title></title>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular.min.js"></script>
	<script type="text/javascript">
		var app = angular.module("app", []);
		app.controller("PostController", function($scope, $http){
			$scope.SendData = function(){
				/*
				data = {
						firstName: $scope.firstName,
						lastName: $scope.lastName
					};
				
				$http.post("data.php",data).then(function(data){
					$scope.name = data.data.fullname;
				});*/
				$http({
					url: "data.php",
					method: "POST",
					data: {firstName: $scope.firstName,
						lastName: $scope.lastName}
				}).then(function(data){
					$scope.name = data.data.fullname;
				});
			};
		});

	</script>
</head>
<body>
<div ng-app="app" ng-controller="PostController">
    <p>First Name: <input type="text" name="firstName" ng-model="firstName" required /></p>
    <p>Last Name: <input type="text" name="lastName" ng-model="lastName" required /></p>
    <button ng-click="SendData()">Submit</button>
    <hr />
    {{ name }}
</div>

</body>
</html>

```

-- file .php

```javascript
<?php 
$fileData = file_get_contents("php://input");
$objFileData = json_decode($fileData);

$firstName = $objFileData -> firstName;
$lastName = $objFileData -> lastName;

$data = [
	"fullname" => $firstName ." ". $lastName
];
echo json_encode($data);
?>
```

##Table

Hiển thị bảng với AngularJS

```javascript
<!DOCTYPE html>
<html>
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="customersCtrl"> 

<table>
  <tr ng-repeat="x in names">
    <td>{{ x.Name }}</td>
    <td>{{ x.Country }}</td>
  </tr>
</table>

</div>

<script>
var app = angular.module('myApp', []);
app.controller('customersCtrl', function($scope, $http) {
    $http.get("http://www.w3schools.com/angular/customers.php")
    .then(function (response) {$scope.names = response.data.records;});
});
</script>

</body>
</html>

```


