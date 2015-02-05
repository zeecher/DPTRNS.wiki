# **Design Patterns**
***

1. Builder



`<?php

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

}`