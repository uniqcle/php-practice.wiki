* [xml2array](https://htmlweb.ru/php/example/xml2array.php)

## Anonymous Function
```php
function createDiscount($limit, $percent)
{
    return function ($cost) use ($limit, $percent)
    {
        if ($cost >= $limit) {
            return $cost * (1 - $percent / 100);
        } else {
            return $cost;
        }
    };
}

$discount1 = createDiscount(1000, 5);
$discount2 = createDiscount(2000, 7);

echo $discount1(1200) . PHP_EOL;
echo $discount2(1200) . PHP_EOL;
```