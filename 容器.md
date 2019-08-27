容器在框架中起到非常重要的作用，你也可以在 application 初始化时选择使用自己熟悉的 PSR-11 标准容器，只要实现  `Psr\Container\ContainerInterface` 接口就可以了。

获取容器的方式有两种
1. 在外部定义容器实例，并在 application 初始化时传入容器；
```php
use ConstanzeStandard\Fluff\Application;

$app = new Application($container);  // 传入自己的容器实例
```

2. 通过 `Application::getContainer` 方法获取容器。
```php
$container = $app->getContainer();
```

Fluff 使用 `Beige\Psr11\Container` 作为默认的容器，它是支持两种类型的设值：`直接设值`和`definition`.
```php
use Monolog\Logger;
use Beige\Psr11\Container;
use Beige\Psr11\DefinitionCollection;
use ConstanzeStandard\Fluff\Application;

// 设置 definition
$definitionCollection = new DefinitionCollection();
$definitionCollection[Logger::class] = function($c) {
    return new Logger('name');
};

$container = new Container([], $definitionCollection);
$container->set('foo', 'bar');  // 直接设值

$app = new Application($container);
```
definition 是对数据的定义，当第一次访问数据时，容器通过 definition 初始化数据并装入容器，definition 只在需要时生成数据，可以减少系统消耗。Container 将数据与 definition 完全区分，这样可以更清晰的划分数据类型。

关于 `Beige\Psr11` 的更多使用方法，请参阅 [beige-psr11 主页](https://github.com/speed-sonic/beige-psr-11)。
