# Coinbase API endpoint fetcher
```php
$pool = new PromisePool($this);

$promise = new ThreadedPromise(function (): string {
    $request = Internet::getURL("https://api.coinbase.com/v2/currencies");
    return $request->getBody();
});

$promise
    ->then(fn(string $response): array => json_decode($response, true))
    ->then(fn(array $response) => var_dump($response))
    ->catch(fn(PromiseError $error) => var_dump($error->getMessage()));

$pool->addPromise($promise);
```
