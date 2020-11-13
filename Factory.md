* [Static Factory]()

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

