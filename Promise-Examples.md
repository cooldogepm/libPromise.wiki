# Hello world
```php
$promise = new Promise(function (): string {
    return "Hello world";
});

$promise
    ->then(function (string $response): void {
        var_dump($response);
    })
    ->settle();
```