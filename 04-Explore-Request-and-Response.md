### Explore Request 
The request object uses dependency injection instead of Facades. 

* Accessing the Request object
```
public function store(\Illuminate\Http\Request $request)
```

* Access Request parameters 
```
$data = $request->input()
```

### Explore Name Routes 

* Create a reference to a named route
```
// routes.php
$app->post('/', ['as' => 'resources.store', 'uses' => 'ResourceController@store']);
```
```
// controller.php
$url = route('resource.show', ['resource'=>1])
```

### Explore Response
The Response object has a helper `response()` which uses the response Factory.
```
return response($content)
```