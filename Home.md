# **Design Patterns**
***

1. Builder


Hi, could anybody tell me how to access request headers during unit testing?
Here is my code:

`use Illuminate\Http\Response;`

`class RequestTest extends TestCase {`

    `public $response;`

    `function __construct()`
    `{`
        `$this->response = new Response();`
    `}`


    `public function testHeader()`
    `{`

        `$this->call('POST', '/test', ['params' => 'array'], [], ['HTTP_Authorization' => 'header']);`

        `$foo = $this->response->getContent();`

        `$this->assertEquals('header',$foo);`
    `}`

`}`

`//routes.php`
`Route::post('/test', function()`
`{`
	`return \Request::header('Authorization');`

`});`

