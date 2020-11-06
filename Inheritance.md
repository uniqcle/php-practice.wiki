## Basics of Inheritance

<details> 

<summary> Наследование простого класса </summary> 

```php
namespace lesson03\example1\demo03;

class Base
{
    public $name = 'Vasya';

    public function first()
    {
        return 'first';
    }
}

class Sub extends Base
{
    public $date = '2000-01-12';
}

$base = new Base();

echo $base->first() . PHP_EOL;

$sub = new Sub();

echo $sub->first() . PHP_EOL;
```

</details>

<details> 
<summary> Добавление новых аттрибутов через конструктор </summary> 

```php
class Base
{
    public $name;
    public $email;

    public function __construct($name, $email)
    {
        $this->name = $name;
        $this->email = $email;
    }
}

class Sub extends Base
{
    public $status;

    public function __construct($name, $email, $status)
    {
        $this->status = 1;
        parent::__construct($name, $email);
    }
}

new Base('Vasya', 'admin@mail.ru');
new Sub('Vasya', 'admin@mail.ru', 1);
```

</details>

<details> 
<summary> Public, private, protected </summary> 

**Приватный метод** (свойство) (он же private) - такой метод (свойство), доступ к которому можно получить только из того же класса (или объекта того же класса).

**Защищенный метод** (свойство) (он же protected) - такой метод (свойство), доступ к которому можно получить только из того же класса (или объекта того же класса) и из его наследников.

**Публичный метод** (свойство) (он же public) - такой метод (свойство), доступ к которому можно получить откуда угодно - извне определенного класса, из объекта определенного класса, из наследников.

```php
class Base 
{
	public $name; 
	public $email;

	protected function first(){
		return 'first +' . $this->second(); 
	}

	private function second(){
		return 'second'; 
	}
}

class Sub extends Base
{
	public function subFirst(){
		return 'extended ' . $this->first(); // пройдет
	}

	public function subSecond(){
		return 'extended '. parent::second(); // ошибка доступа
	}
}

$sub = new Sub(); 

echo $sub->subFirst(); 

echo $sub->subSecond(); 
```

</details>

<details> 
<summary> Наследование статических методов.  </summary> 

```php
class Base
{
	public static function first(){
		return 'first '. self::second(); // Base::second
	}

	public static function second(){
		return 'second'; 
	}
}

class Sub extends Base
{
	public static function second(){
		return 'extended second'; 
	}
}

//echo Base::first(); 
echo Sub::first(); // Выведет first, т.к Base::second() из 1-го класса
```

</details>

<details> 
<summary> Для наследования вниз статического метода используют static:: </summary> 

```php
class Base
{
    public static function first()
    {
        return 'first + ' . static::second();
    }

    public static function second()
    {
        return 'second_1';
    }
}

class Sub extends Base
{
    public static function second()
    {
        return 'second_2';
    }
}

echo Base::first() . PHP_EOL;

echo Sub::first() . PHP_EOL;
```

</details>

<details> 
<summary> Аналогично и с переопределением констант </summary> 

```php
class Base
{
	const ACTIVE = 1;  

	public static function first(){
		return 'first + '; 
	}

	public static function second(){
		return 'second +' . static::ACTIVE; // self - 1, static - 2
	}
}

class Sub extends Base 
{
	const ACTIVE = 2; 

	public static function first(){
		return 'firstSub'; 
	}
}

echo Sub::second(); 
```

</details>

<details> 
<summary> Класс от которого только наследуемся, но не работаем с ним abstract class </summary> 

```php
abstract class Base
{
    public function first()
    {
        return 'first + ' . $this->second();
    }

    protected function second()
    {
        return 'second';
    }
}

class Sub1 extends Base
{
}

class Sub2 extends Base
{
    protected function second()
    {
        return 'second_2';
    }
}

$base = new Sub1();

echo $base->first() . PHP_EOL;

$base = new Sub2();

echo $base->first() . PHP_EOL;
```

</details> 
 
<details> 
<summary> final class Класс от которого нельзя наследоваться </summary> 

```php
final class Base
{
    public function first()
    {
        return 'first';
    }
}

class Sub1
{
    final public function second()
    {
        return 'second';
    }
}

class Sub2 extends Sub1
{
    protected function third()
    {
        return 'third';
    }
}

$base = new Sub1();

echo $base->first() . PHP_EOL;

$base = new Sub2();

echo $base->first() . PHP_EOL;
```

</details>

```php
//notebookProduct
class NotebookProduct extends Product
{

    public $cpu;

    public function __construct($name, $price, $cpu)
    {
        parent::__construct($name, $price);
        $this->cpu = $cpu;
    }
...
}
```

```php
// Product
class Product
{

    public $name;
    public $price;

    public function __construct($name, $price)
    {
        $this->name = $name;
        $this->price = $price;
    }
...
}
```

## Class Animal, Dog, Cat, Tiger

<details> 
<summary> Class Animal </summary> 

```php
abstract class Animal
{
	public $color;
	public $weight; 

	abstract function voice(); 
}

interface Eatable
{
	// может быть без методов
}

class Dog extends Animal implements Eatable
{
	public $name = 'dog'; 

	public function voice(){
		return 'gav'; 
	}
}

class Cat extends Animal implements Eatable
{

	public $name = 'cat'; 

	public function voice(){
		return 'mya'; 
	}
}

class Tiger extends Animal
{
	public function voice(){
		return 'r-r-r-r'; 
	}

	public function eat(Eatable $eat){
		/*if($eat instanceof Tiger){
			throw new \Exception('Я не ем самого себя');
		}*/
		...
		return 'Я съел животное '.$eat->name; 
	}
}

class Skuns extends Animal
{

	public $name = 'skuns'; 

	public function voice(){
		return ''; 
	}
}

$dog = new Dog(); 
$cat = new Cat(); 

$tiger = new Tiger(); 

echo $tiger->voice(); 
echo $tiger->eat($cat); 
echo $tiger->eat($skuns); 
```

</details>


## Class Parser, Exchanger, Loader

<details> 
<summary> Class Parser, Exchanger имеющие общий метод load </summary> 

```php
class Parser
{
    public function getPage($url) {
        return $this->load($url);
    }

    private function load($url) {
        return file_get_contents($url);
    }
}

class Exchanger
{
    public function getRate($currency) {
        return $this->load('...?id=' . $currency);
    }

    private function load($url) {
        return file_get_contents($url);
    }
}

$parser = new Parser();
$parser->getPage('...');

$exchanger = new Exchanger();
$exchanger->getRate('USD');
```

</details>

<details> 
<summary> Делаем класс Loader и наследуемся от него этим методом loader </summary> 

```php
class Loader
{
    public function load($url) {
        return file_get_contents($url);
    }
}

class Parser
{
    public function getPage($url) {
        $loader = new Loader();
        return $loader->load($url);
    }
}

class Exchanger
{
    public function getRate($currency) {
        $loader = new Loader();
        return $loader->load('...?id=' . $currency);
    }
}

$parser = new Parser();
$parser->getPage('...');

$exchanger = new Exchanger();
$exchanger->getRate('USD');

```

</details>

<details> 
<summary> Создаем объект loader с настройками </summary> 

```php
class Loader
{
    public function load($url) {
        return file_get_contents($url);
    }
}

class Parser
{
    private $loader;

    public function __construct(Loader $loader) {
        $this->loader = $loader;
    }

    public function getPage($url) {
        return $this->loader->load($url);
    }
}

class Exchanger
{
    private $loader;

    public function __construct(Loader $loader) {
        $this->loader = $loader;
    }

    public function getRate($currency) {
        return $this->loader->load('...?id=' . $currency);
    }
}

class SuperLoader extends Loader
{
    public function load($url) {
        return '<html>123</html>';
    }
}

if (TEST) {
    $loader = new SuperLoader();
} else {
    $loader = new Loader();
}

$parser = new Parser($loader);
$parser->getPage('...');

$exchanger = new Exchanger($loader);
$exchanger->getRate('USD');
```

</details>

## Traits

<details> 
<summary> Определяем куски кода и выносим их в отдельные методы </summary> 

```php
use Yii;
use yii\db\ActiveRecord;
use yii\web\UploadedFile;

/**
 * @property $title
 * @property $content
 * @property $filter_content
 * @property $image
 */
class Post extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = strip_tags($this->content);
            return true;
        }
        return false;
    }
}

/**
 * @property $file
 */
class Article extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $file = $this->file;
            if ($file && $file instanceof UploadedFile) {
                $fileName = uniqid() . '.' . $file->getExtension();
                $file->saveAs(Yii::getAlias('@web/uploads') . DIRECTORY_SEPARATOR . $fileName);
                $this->file = $fileName;
            }
            return true;
        }
        return false;
    }
}
```

</details>

<details> 
<summary> Используем отдельные методы в классах </summary> 

```php
use Yii;
use yii\db\ActiveRecord;
use yii\web\UploadedFile;

/**
 * @property $title
 * @property $slug
 * @property $content
 * @property $filter_content
 * @property $image
 */
class Post extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = $this->filter($this->content);
            return true;
        }
        return false;
    }

    private function filter($content)
    {
        return strip_tags($content);
    }
}

/**
 * @property $content
 * @property $filter_content
 */
class Page extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = $this->filter($this->content);
            return true;
        }
        return false;
    }

    private function filter($content)
    {
        return strip_tags($content);
    }
}

/**
 * @property $file
 */
class Article extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            if ($this->file && $this->file instanceof UploadedFile) {
                $this->file = $this->upload($this->file);
            }
            return true;
        }
        return false;
    }

    private function upload(UploadedFile $file)
    {
        $fileName = uniqid() . '.' . $file->getExtension();
        $file->saveAs(Yii::getAlias('@web/uploads') . DIRECTORY_SEPARATOR . $fileName);
        return $fileName;
    }
}
```

</details>

<details> 
<summary> Создаем отдельные классы (в качестве прокладки) между моделью и ActiveRecord </summary> 

```php
use Yii;
use yii\db\ActiveRecord;
use yii\web\UploadedFile;

class FilterModel extends ActiveRecord
{
    protected function filter($content) {
        return strip_tags($content);
    }
}

class UploadModel extends ActiveRecord
{
    protected function upload(UploadedFile $file) {
        $fileName = uniqid() . '.' . $file->getExtension();
        $file->saveAs(Yii::getAlias('@web/uploads') . DIRECTORY_SEPARATOR . $fileName);
        return $fileName;
    }
}

/**
 * @property $created_at
 * @property $content
 * @property $filter_content
 */
class News extends FilterModel
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            if (!$this->created_at) $this->created_at = time();
            $this->filter_content = $this->filter($this->content);
            return true;
        }
        return false;
    }
}

/**
 * @property $content
 * @property $filter_content
 * @property $file
 */
class Article extends UploadModel
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = $this->filter($this->content);
            if ($this->file && $this->file instanceof UploadedFile) {
                $this->file = $this->upload($this->file);
            }
            return true;
        }
        return false;
    }
}
```

</details>

<details> 
<summary> Используем Traits </summary> 

Но если необходимо унаследоваться от разных классов и избежать множественного наследования

```php
use Yii;
use yii\db\ActiveRecord;
use yii\web\UploadedFile;

trait FilterTrait
{
    protected function filter($content) {
        return strip_tags($content);
    }
}

trait UploadTrait
{
    protected function upload($file) {
        $fileName = uniqid() . '.' . $file->getExtension();
        $file->saveAs(Yii::getAlias('@web/uploads') . DIRECTORY_SEPARATOR . $fileName);
        return $fileName;
    }
}

/**
 * @property $title
 * @property $slug
 * @property $content
 * @property $filter_content
 * @property $image
 */
class Post extends ActiveRecord
{
    use FilterTrait, UploadTrait;

    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = $this->filter($this->content);
            $this->image = $this->upload($this->image);
            return true;
        }
        return false;
    }
}

/**
 * @property mixed content
 * @property string filter_content
 */
class Page extends ActiveRecord
{
    use FilterTrait;

    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = $this->filter($this->content);
            return true;
        }
        return false;
    }
}

/**
 * @property int create_at
 * @property string filter_content
 * @property mixed content
 * @property mixed image
 */
class Article extends ActiveRecord
{
    use FilterTrait, UploadTrait;

    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            if (empty($this->create_at)) {
                $this->create_at = time();
            }
            $this->filter_content = $this->filter($this->content);
            if ($this->image && $this->image instanceof UploadedFile) {
                $this->image = $this->upload($this->image);
            }
            return true;
        }
        return false;
    }
}
```

</details>

<details> 
<summary> Либо как вариант использования статических Helper'ов </summary> 

```php
use Yii;
use yii\db\ActiveRecord;
use yii\web\UploadedFile;

class FilterHelper
{
    public static function filter($content) {
        return strip_tags($content);
    }
}

class UploadHelper
{
    public static function upload($file) {
        $fileName = uniqid() . '.' . $file->getExtension();
        $file->saveAs(Yii::getAlias('@web/uploads') . DIRECTORY_SEPARATOR . $fileName);
        return $fileName;
    }
}

/**
 * @property $title
 * @property $slug
 * @property $content
 * @property $filter_content
 * @property $image
 */
class Post extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = FilterHelper::filter($this->content);
            $this->image = UploadHelper::upload($this->image);
            return true;
        }
        return false;
    }
}

/**
 * @property mixed content
 * @property string filter_content
 */
class Page extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            $this->filter_content = FilterHelper::filter($this->content);
            return true;
        }
        return false;
    }
}

/**
 * @property int create_at
 * @property string filter_content
 * @property mixed content
 * @property mixed image
 */
class Article extends ActiveRecord
{
    public function beforeSave($insert)
    {
        if (parent::beforeSave($insert)) {
            if (empty($this->create_at)) {
                $this->create_at = time();
            }
            $this->filter_content = FilterHelper::filter($this->content);
            if ($this->image && $this->image instanceof UploadedFile) {
                $this->image = UploadHelper::upload($this->image);
            }
            return true;
        }
        return false;
    }
}
```

</details>