# **Design Patterns**
***

1. Builder


Hi, could anybody tell me how to access request headers during unit testing?
Using following code but getting errors

![](http://s27.postimg.org/i40sdbm0j/Screenshot_from_2015_02_05_17_55_33.jpg)

![](http://s4.postimg.org/e99o1j2od/Screenshot_from_2015_02_05_17_49_40.jpg)

```
<?php

use Illuminate\Http\Response;

class RequestTest extends TestCase {

    public $response;

    function __construct()
    {
        $this->response = new Response();
    }


    public function testHeader()
    {

        $this->call('POST', '/test', ['params' => 'array'], [], ['HTTP_Authorization' => 'header']);

        $foo = $this->response->getContent();

        $this->assertEquals('header',$foo);
    }

}

//routes.php
Route::post('/test', function()
{
	return \Request::header('Authorization');

});

```

