```php
namespace Uniqcle\OOP\Multitone;

class FileSave
{
    private $filePath;

    private static $_instance = []; // объект указанного класса

    private function __construct($str){
        $this->filePath = $str . '-' . md5(microtime()).'.txt';
    }

    public static function getInstance($str) : FileSave {

        //instanceof
        if (!isset(self::$_instance[$str])) {
            self::$_instance[$str] = new static($str);
        }
        return self::$_instance[$str];
    }

    public static function removeInstance($instanceName)
    {
        if (array_key_exists($instanceName, static::$instances)) {
            unset(static::$_instance[$instanceName]);
        }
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
$file = FileSave::getInstance('user-logs');
$file->save();

$file = FileSave::getInstance('system-logs');
$file->save();
```

еще https://makedev.org/patterns/creational/multiton.html 