Fluff 的路由机制很简单，有时我们希望对 URL 参数进行检查和过滤，这里实现一种针对 URL 参数的正则表达式过滤器：
```php
use Psr\Http\Message\ServerRequestInterface;
class RegexFilter
{
    const IS_NUMERIC = '^[0-9]+$';

    const IS_WORD = '^\w$';

    public function __invoke(ServerRequestInterface $serverRequest, array $options, $params)
    {
        foreach ($options as $paramName => $regex) {
            if (isset($params[$paramName])) {
                if (! preg_match('/' . $regex . '/', $params[$paramName])) {
                    return false;
                }
            }
        }
        return true;
    }
}
```