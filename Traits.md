```php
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
```