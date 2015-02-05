# **Design Patterns**
***

1. Builder


Hi, could anybody tell me how to access request headers during unit testing?
Here is my code:


```

Route::post('/test', function()
{
	return \Request::header('Authorization');

});

```

