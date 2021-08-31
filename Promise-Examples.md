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

# JSON decoder
```php
$promise = new Promise(function (): string {
    return json_encode([
        "name" => "john",
        "lastName" => "smith",
        "age" => 40
    ]);
});

$promise
    ->then(function (string $response): array {
        return json_decode($response, true);
    })
    ->then(function (array $response): void {
        var_dump($response);
    })
    ->settle();
```