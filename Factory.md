* [Static Factory](https://github.com/uniqcle/php-practice/wiki/Factory#static-factory)
* [Factory Method](https://github.com/uniqcle/php-practice/wiki/Factory#factory-method)
* Abstract Factory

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

<details>
<summary> Простая реализация </summary>

```php
namespace Uniqcle\OOP\FactoryMethod;

interface ISaveFactory
{
    public function createSaver() : ISave;
}
```
```php
namespace Uniqcle\OOP\FactoryMethod;
// Создание объекта класса FileSave
class FileSaveFactory implements ISaveFactory
{
    private $filepath;

    public function __construct(string $filepath){
        $this->filepath = $filepath;
    }

    public function createSaver(): ISave
    {
        return new FileSave($this->filepath);
    }
}
```
```php
namespace Uniqcle\OOP\FactoryMethod;
// Создание объекта класса ApiSave
class ApiSaveFactory implements ISaveFactory
{
    public function __construct(){

    }

    public function createSaver(): ISave
    {
        return new ApiSave();
    }
}
```
```php
namespace Uniqcle\OOP\FactoryMethod;


class ApiSave implements ISave
{
    public function __construct(){

    }

    public function save($message){
        return true;
    }
}
```
```php
namespace Uniqcle\OOP\FactoryMethod;


interface ISave
{
    public function save(string $message);
}
```
```php
namespace Uniqcle\OOP\FactoryMethod;


class FileSave implements ISave
{
    private $filepath;

    public function __construct($filepath){
        $this->filepath = $filepath;
    }

    public function save(string $message){
        file_put_contents($this->filepath, $message);
    }

}
```

</details>

## Abstract Factory