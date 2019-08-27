容器在框架中起到非常重要的作用，Fluff 使用 `Beige\Psr11\Container` 作为默认的容器，你也可以在 application 初始化时选择使用自己熟悉的 PSR-11 标准容器，只要实现 `Psr\Container\ContainerInterface` 接口即可。
```php
use ConstanzeStandard\Fluff\Application;

$app = new Application($container);  // 传入自己的容器实例
```
