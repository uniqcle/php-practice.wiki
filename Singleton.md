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

### Basic Template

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
 
<details>
<summary> Реализация паттерна Singleton </summary>

```lib\Singleton\FileSave.php```

```php
namespace Uniqcle\OOP\Singleton;

class FileSave
{
    private $filePath;

    private static $_instance; // объект указанного класса

    private function __construct(){
        $this->filePath = md5(microtime()).'.txt';
    }

    public static function getInstance() : FileSave {

        if (self::$_instance === null) {
            self::$_instance = new static();
        }
        return self::$_instance;
    }

    public function save(){
        $content = "text";
        if(file_exists($_SERVER['DOCUMENT_ROOT']. '/logs/'. $this->filePath)){
            $content = file_get_contents($_SERVER['DOCUMENT_ROOT']. '/logs/'. $this->filePath ). $content;
        }

        file_put_contents( $_SERVER['DOCUMENT_ROOT']. '/logs/'. $this->filePath, $content);
    }

    private function __clone(){}
    private function __wakeup(){}
}
```

```php
use \Uniqcle\OOP\Singleton\FileSave;
...
$file = FileSave::getInstance();
$file->save();
```

</details>

