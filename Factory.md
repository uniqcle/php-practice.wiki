* [Static Factory](https://github.com/uniqcle/php-practice/wiki/Factory#static-factory)
* [Factory Method](https://github.com/uniqcle/php-practice/wiki/Factory#factory-method)

## Static Factory

```php
namespace Uniqcle\OOP\StaticFabric;

interface IFactory {
    public function save();
}
```
```php
namespace Uniqcle\OOP\StaticFabric;

class Factory implements IFactory{

    public function save(){
        echo 'save data';
    }
}
```
```php
namespace Uniqcle\OOP\StaticFabric;

// Класс посредник для создания объекта класса Factory
class StaticFactory{

    public static function create(string $type) : IFactory {
        return new $type();
    }
}
```
```php
// in code
$obj = StaticFactory::create('\Uniqcle\OOP\StaticFabric\Factory');
$obj->save();
```

## Factory Method

```php
abstract class Product{
}

class ProductA extends Product{
}

class ProductB extends Product{
}

abstract class FactoryAbstract{
	public function create($type) {
        switch ($type) {
            case'A':
                return new ProductA();
            case'B':
            default:
                return new ProductB();
        }
    }
 }

class Factory extends FactoryAbstract{
}

$factory = new Factory();
$productA = $factory->create('A');
```