很多地方需要创建 response 对象，这就造成了一个问题，一方面我们不希望把同一个过程写的到处都是，另一方面在业务逻辑中实例化类，会给之后的测试带来麻烦，所以建议将 response 的创建和维护权限移交给容器：

```php
use Beige\Psr11\Container;
use Beige\Psr11\DefinitionCollection;
use GuzzleHttp\Psr7\Response;
use Psr\Container\ContainerInterface;
use Psr\Http\Message\ResponseInterface;
use ConstanzeStandard\Fluff\Application;

$definitionCollection = new DefinitionCollection();

$definitionCollection['response'] = function($c, $httpCode, $header, $body) {
    return new Response($httpCode, $header, $body);
};

$container = new Container([], $definitionCollection);
$app = new Application($container);
```
这里我们使用的是 Fluff 默认的容器 `Beige\Psr11\Container`，将 response 的创建定义保存到 container 中，我们就可以利用 `Beige\Psr11\Container::make` 方法创建 response 了：
```php
use Beige\Psr11\Container;
use Psr\Http\Message\ResponseInterface;

UserController
{
    public function index(Container $container)
    {
        $response = $container->make(
            'response', 200, ['Content-Type' => 'text/html'], 'Hello Alex'
        );
        return $response;
    }
}
```
现在，我们把 response 的创建过程分离了出来，我们可以很方便的维护一份代码了。

也许这里的 response 并没有明显的体现出控制反转意义，控制反转不仅能够将代码集中维护，还能让测试程序利用 mock 技术方便的创建出桩件对象，这将大大的提高工作效率。
