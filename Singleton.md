[```DesignPatternsPHP```](https://designpatternsphp.readthedocs.io/ru/latest/README.html)

https://refactoring.guru/ru/design-patterns/php

<details>
<summary> Singleton </summary>

> Позволяет содержать только один экземпляр объекта в приложении, которое будет обрабатывать все обращения, запрещая создавать новый экземпляр.

```composer.json```

```
...
    "autoload": {
        "psr-4": {
            "Skillbox\\": "../local/php_interface/skillbox/class/",
            "OOP\\Singleton\\": "../local/php_interface/oop/Singleton",
            "OOP\\Traits\\" : "../local/php_interface/oop/traits"
        }
    }
```

```local/php_interface/oop/Singleton/Singleton.php```

```php
namespace OOP\Singleton;

use OOP\Traits\TSingleton;

final class Singleton
{
    use TSingleton;
}
```

```local/php_interface/oop/traits/TSingleton.php```

```php
namespace OOP\Traits;

use OOP\Singleton\Singleton;

trait TSingleton{

    private static $instance;

    public static function getInstance() : Singleton
    {
        if (static::$instance === null) {
            static::$instance = new static();
        }

        return static::$instance;
    }

    private function __construct(){

    }
}
```
```index.php```
```php
use \OOP\Singleton\Singleton;

$item1 = Singleton::getInstance();
$item2 = Singleton::getInstance();

var_dump($item1);
var_dump($item2);
```

</details>

