Fluff 的核心是一个“调用器”，首先实例化 `Application`, 然后执行 Application 对象调用 controller, 一个最简单的应用就大功告成了！
```php
use ConstanzeStandard\Fluff\Application;

$app = new Application();

$app(function($who) {
    return $who;
}, ['who' => 'Alex']);
```
以上是一个基本示例，如你所见，Application 调用了一个闭包（controller），并将 controller 所需的参数通过 Application 的第二个参数以 mapping 的形式传入，并且，mapping 并不关心参数的顺序，只要参数名称相对应即可。controller 的返回值也将作为 `$app` 的返回值返回。

## 依赖注入
Application 支持依赖注入，如果 controller 使用类型提示（type-hint）的形式声明参数，Application 将从 controller 中查询依赖对象并注入实例。
```php
use Monolog\Logger;

$container = $app->getContainer();
$container->set(Logger::class, new Logger('name'));

$app(function(Logger $logger, $who) {
    $logger->info($who . ' is visited!');
    return $who;
}, ['who' => 'Alex']);
```

## 多种形式的 controller
在上面的案例中，我们使用了 controller 的一种形式：闭包，除此之外，Fluff 也支持多种形式的 controller，它可以是：闭包、函数名称和数组。我们已经见过了闭包形式的 controller，下面展示剩余的两种形式：
- 以函数名称作为 controller
```php
function whoImI($who) {
    return $who;
}

$app('whoImI', ['who' => 'Alex']);
```

- 以数组作为 controller
```php
class UserController
{
    public function whoImI($who)
    {
        return $who;
    }
}

$app([UserController::class, 'whoImI'], ['who' => 'Alex']);
```
数组形式可以将类方法作为 controller。数组的第一项是类的名称，第二项是方法名称，如果省略第二项，则默认为 `index` 方法。你也可以通过设置项 `default_controller_method` 来修改默认值。
