Fluff 可以针对 Exception 的类型做出响应，但不包括 Error 类型，所以，如果你想监听 Error，就要将 Error 类型转换为 ErrorException 类型：
```php
set_error_handler(function ($severity, $message, $file, $line) {
    if (!(error_reporting() & $severity)) {
       // This error code is not included in error_reporting
       return;
    }
    throw new ErrorException($message, 0, $severity, $file, $line);
});
```