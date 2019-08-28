当调用 `Application::start` 方法时，需要传入一个 `Psr\Http\Message\ServerRequestInterface` 实例，也就是说，Fluff 不负责创建 server-side request 对象，这一任务交给你来完成。

从零开始创建 request 对象是个有些繁琐的工作，最好的办法是利用已有的第三方库，如 `nyholm/psr7-server` 和 `guzzlehttp/psr7`, 它们都包含了可以根据当前环境生成 ServerRequest 的 factory 类。实际上，不仅是创建 request，Fluff 主张在开发中遇到的绝大部分问题，都应该利用已有的资源加以解决，这不但节省时间和精力，也能减少失误。

但这里仍然给出一套创建 ServerRequest 的程序，仅供参考：
```php
use GuzzleHttp\Psr7\ServerRequest;
use GuzzleHttp\Psr7\Uri;

$server = $_SERVER;
$headers = [];

if (false === isset($server['REQUEST_METHOD'])) {
    $server['REQUEST_METHOD'] = 'GET';
}
$httpMethod = $server['REQUEST_METHOD'] ?? 'GET';
$protocol = str_replace('HTTP/', '', $server['SERVER_PROTOCOL'] ?? '1.1');

foreach ($server as $key => $value) {
    if ($value && 0 === \strpos($key, 'HTTP_')) {
        $name = \strtr(\strtolower(\substr($key, 5)), '_', '-');
        $headers[$name] = $value;
    }
}

$uri = new Uri();
$uri = $uri->withScheme($server['REQUEST_SCHEME'] ?? ($server['HTTPS'] ? 'https' : 'http'));
$uri = $uri->withPort($server['SERVER_PORT'] ?? null);
$uri = $uri->withHost($server['SERVER_NAME']);
$uri = $uri->withPath(\current(\explode('?', $server['REQUEST_URI'])));
$uri = $uri->withQuery($server['QUERY_STRING'] ?? '');

$serverRequest = new ServerRequest($method, $uri, $server);
foreach ($headers as $name => $value) {
    $serverRequest = $serverRequest->withAddedHeader($name, $value);
}

$serverRequest = $serverRequest
    ->withProtocolVersion($protocol)
    ->withCookieParams($_COOKIE)
    ->withQueryParams($_GET)
    ->withParsedBody($_POST);

```
这是一个简易的过程，强烈建议使用更加严谨的专业组件构建 request.