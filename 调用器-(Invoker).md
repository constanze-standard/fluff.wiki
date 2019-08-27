Application 能够调用和注入 controller 依赖于内部的调用器 `Invoker`. 你也可以在 Application 外部通过 `Application::getInvokerProxy` 方法获取 Invoker 的代理(invoker proxy)，获得 Invoker 服务的部分功能。

```php
use ConstanzeStandard\Fluff\Application;

$app = new Application();
$invokerProxy = $app->getInvokerProxy();
```

invoker proxy 支持三种调用方式：
1. 调用 callable 对象：
```php
$container->set(Logger::class, new Logger('name'));

$invokerProxy->call(function(Logger $logger, $name) {
    $logger->info($name . ' is visited!');
    return $name;
}, ['name' => 'Alex']);
```

2. 对类进行初始化：
```php
class TestInvoker
{
    public function __construct(Logger $logger, $name)
    {
        $this->logger = $logger;
        $this->name = $name;
    }
}

$testInvoker = $invokerProxy->new(TestInvoker::class, ['name' => 'Alex']);
```

3. 调用对象方法
```php
class TestInvoker
{
    public function foo(Logger $logger, $name)
    {
        $logger->info($name . ' is visited!');
        return $name;
    }
}

$invokerProxy->callMethod($testInvoker, 'foo', ['name' => 'Alex']);
```
invoker proxy 看上去与 `Application::__invoke` 的机制很相似，实际上，Application 就是在内部使用了 Invoker 服务实现了对 controller 的调用，只是 Invoker 作为系统的底层服务，部分功能被 Application 征用了，所以外部程序需要使用代理访问。

在某些场景下，Invoker 是非常有用的，比如，我们在定义某些 Service 时，可能需要使用其他服务，这时，我们可以用 invoker proxy 初始化 Service 对象，让 Service 的构造方法变得可注入。
```php
class UserService {
    ...
}

$container->set(Logger::class, $invokerProxy->new(UserService::class));
```

Invoker 服务是可替换的，通过在容器中定义 `Beige\Invoker\Interfaces\InvokerInterface` 的实例即可。
```php
use Beige\Invoker\Interfaces\InvokerInterface;

class CustomInvoker implements InvokerInterface {
    ...
}

$container->set(InvokerInterface::class, new CustomInvoker);
```
