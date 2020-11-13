## Creating/Cloning/Deleting Object
<details> 
<summary> Создание класса, объекта, присвоение значений </summary> 

```php
namespace lesson02\example1\demo01;

class Student
{
    var $firstName;
    var $lastName;
    var $birthDate;

    function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName;
    }
}

$student = new Student;

$student->firstName = 'Vasya';
$student->lastName = 'Pupkin';

echo $student->getFullName() . PHP_EOL;
```

</details>

<details> 
<summary> Копирование, удаление объектов </summary> 

```php
namespace lesson02\example1\demo04;

class Student
{
    public $firstName;
    public $lastName;

    public function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName;
    }
}

$student1 = new Student();
$student2 = $student1;

echo $student1->getFullName() . PHP_EOL;
echo $student2->getFullName() . PHP_EOL;

$student1 = null;
unset($student2);
```

</details>

## Methods 

<details> 
<summary> Метод переименования значений свойств объекта </summary> 

```php
namespace lesson02\example1\demo07;

use InvalidArgumentException;

class Student
{
    public $firstName;
    public $lastName;

    public function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName;
    }

    public function rename($firstName, $lastName)
    {
        if (empty($firstName)) {
            throw new InvalidArgumentException('Введите имя');
        }
        if (empty($lastName)) {
            throw new InvalidArgumentException('Введите фамилию');
        }
        $this->lastName = $lastName;
        $this->firstName = $firstName;
    }
}

$student = new Student();

$student->firstName = 'Vasya';
$student->lastName = 'Pupkin';

echo $student->getFullName() . PHP_EOL;

$student->rename('Petya', 'Ivanov');

echo $student->getFullName() . PHP_EOL;
```

</details>

<details> 
<summary> Private свойства, работа через методы. Проверка Исключениями </summary> 

```php
namespace lesson02\example1\demo08;

use InvalidArgumentException;

class Student
{
    private $firstName;
    private $lastName;

    public function rename($firstName, $lastName)
    {
        if (empty($firstName) || empty($lastName)) {
            throw new InvalidArgumentException('Введите имя и фамилию');
        }
        $this->lastName = $lastName;
        $this->firstName = $firstName;
    }

    public function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName;
    }
}

$student = new Student();

$student->rename('Petya', 'Ivanov');

echo $student->getFullName() . PHP_EOL;
```

</details>

<details> 
<summary> Геттеры - получение значений единичных свойств </summary> 

```php
namespace lesson02\example1\demo09;

use InvalidArgumentException;

class Student
{
    private $firstName;
    private $lastName;

    public function rename($firstName, $lastName)
    {
        if (empty($firstName) || empty($lastName)) {
            throw new InvalidArgumentException('Введите имя и фамилию');
        }
        $this->lastName = $lastName;
        $this->firstName = $firstName;
    }

    public function getFirstName()
    {
        return $this->firstName;
    }

    public function getLastName()
    {
        return $this->lastName;
    }

    public function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName;
    }
}

$student = new Student();

$student->rename('Petya', 'Ivanov');

echo $student->getFirstName() . PHP_EOL;
echo $student->getLastName() . PHP_EOL;
echo $student->getFullName() . PHP_EOL;
```

</details>

<details> 
<summary> Конструктор. Передача данных при создании объекта </summary> 

```php
namespace lesson02\example1\demo11;

use InvalidArgumentException;

class Student
{
    private $firstName;
    private $lastName;
    private $birthDate;

    public function __construct($firstName, $lastName, $birthDate)
    {
        if (empty($firstName) || empty($lastName) || empty($birthDate)) {
            throw new InvalidArgumentException('Некорректные данные');
        }
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function rename($firstName, $lastName)
    {
        if (empty($firstName) || empty($lastName)) {
            throw new InvalidArgumentException('Введите имя и фамилию');
        }
        $this->lastName = $lastName;
        $this->firstName = $firstName;
    }

    public function getFullName() { return $this->lastName . ' ' . $this->firstName; }
    public function getFirstName() { return $this->firstName; }
    public function getLastName() { return $this->lastName; }
    public function getBirthDate() { return $this->birthDate; }

    public function getAge() { return ''; }
}

$student = new Student('Petya', 'Ivanov', '1995-08-26');

echo $student->getFullName() . PHP_EOL;

$student->rename('Vasya', 'Pupkin');

echo $student->getFullName() . PHP_EOL;
```

</details>

<details> 
<summary> Деструктор. Выполняется при удалении объекта </summary> 

```php
namespace lesson02\example1\demo12;

class Reader
{
    private $file;

    public function __construct($fileName)
    {
        $this->file = fopen($fileName, 'r');
    }

    public function __destruct()
    {
        fclose($this->file);
    }
}
```

</details>

## Magic Methods

<details> 

<summary> Магические методы get, set, isset, unset </summary> 

Работает с теми полями, которых нет в объекте. 

```php
namespace lesson02\example1\demo13;

class Student
{
    public function __get($name)
    {
        return 'Get ' . $name . PHP_EOL;
    }

    public function __set($name, $value)
    {
        echo 'Set ' . $name . ' ' . $value . PHP_EOL;
    }

    public function __isset($name)
    {
        echo 'Isset ' . $name . PHP_EOL;
    }

    public function __unset($name)
    {
        echo 'Unset ' . $name . PHP_EOL;
    }
}

$student = new Student();

$student->asdf = '001';
if (isset($student->asdf)) {

}
echo $student->asdf . PHP_EOL;
unset($student->asdf);
```

</details>

<details> 
<summary> Пример работы магических методов  </summary> 

```php
namespace lesson02\example1\demo14;

class Student
{
    private $attributes = [];

    public function __get($name)
    {
        return isset($this->attributes[$name]) ? $this->attributes[$name] : null;
    }

    public function __set($name, $value)
    {
        $this->attributes[$name] = $value;
    }

    public function __isset($name)
    {
        return isset($this->attributes[$name]);
    }

    public function __unset($name)
    {
        unset($this->attributes[$name]);
    }
}

$student = new Student();

$student->number = '001';
echo $student->number . PHP_EOL;
```
или так
```php
$student = new \stdClass(); 

$student->name = 'fsadsdfa';

echo $student->name;  
```


</details>

<details> 
<summary> Магический метод __call </summary> 

Вызывается когда нет метода, которого нет в объекте. 

```php
namespace lesson02\example1\demo15;

class Student
{
    public function __call($name, $params)
    {
        return 'Call ' . $name . ' ' . print_r($params, true);
    }
}

$student = new Student();

echo $student->move(123, 12) . PHP_EOL;
```

</details>

<details> 
<summary> Магический метод __toString() </summary> 

Вызывается, когда пытаемся распечатать объект через ```echo```

```php
namespace lesson02\example1\demo16;

class Student
{
    public function __toString()
    {
        return 'Cool object';
    }
}

$student = new Student();

echo 'I print ' . $student . PHP_EOL;
```

</details>

<details> 
<summary> Магический метод __invoke() </summary> 

Из объектов делает функции

```php
namespace lesson02\example1\demo18;

class Student
{
    public function __invoke($id, $str)
    {
        return 'Invoke ' . $id . $str;
    }
}

$student = new Student();

echo $student(123, 'asfddf') . PHP_EOL;
```

</details>

## CONST & static

<details> 
<summary> СONST и define() </summary> 

```php
//Жестко прошиты
const STUDENT_TYPE_OCHN = 1;
const STUDENT_TYPE_ZAOCHN = 2;

//Можно переопределять, напр. где-нибудь в конфиге
define('CONST_NAME', 345); 

if(!defined('CONST_NAME')){
    define('CONST_NAME', 123); 
}

!defined('CONST_NAME') || define('CONST_NAME', 123); 
```

</details>

<details> 
<summary> Работа с константами </summary> 

```php
php

namespace lesson02\example1\demo20;

class Student
{
    const TYPE_OCHN = 1;
    const TYPE_ZAOCHN = 2;

    private $firstName;
    private $lastName;
    private $type;

    public function __construct($firstName, $lastName, $type = self::TYPE_OCHN)
    {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->type = $type;
    }

    public function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName;
    }

    public function getType()
    {
        return $this->type;
    }

    public function isOchn()
    {
        return $this->type === self::TYPE_OCHN;
    }

    public function isZaochn()
    {
        return $this->type === self::TYPE_ZAOCHN;
    }
}

$student1 = new Student('Petya', 'Ivanov');
$student2 = new Student('Vasya', 'Petrov', Student::TYPE_OCHN);
$student3 = new Student('Kolya', 'Sifdorov', Student::TYPE_ZAOCHN);

echo $student1->getFullName() . PHP_EOL;
echo $student2->getFullName() . PHP_EOL;
echo $student3->getFullName() . PHP_EOL;

if ($student1->isOchn()) {
    echo 'Очный' . PHP_EOL;
}
```

</details>

<details> 
<summary> Статические переменные static </summary> 

Принадлежат классу, а не объекту. Выведется одно и тоже число для каждого созданного объекта. 

```php
namespace lesson02\example1\demo21;

class Student
{
    public static $val;

    private $firstName;
    private $lastName;

    public function __construct($firstName, $lastName)
    {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
    }

    public function getFullName()
    {
        return $this->lastName . ' ' . $this->firstName . self::$val;
    }
}

Student::$val = 15;

echo Student::$val . PHP_EOL;
```

</details>

<details> 
<summary> Статические методы. Массив констант </summary> 

```php
namespace lesson02\example1\demo25;

class Student
{
    const TYPE_OCHN = 1;
    const TYPE_ZAOCHN = 2;

    public static function getTypeList()
    {
        return [
            self::TYPE_OCHN => 'Очный',
            self::TYPE_ZAOCHN => 'Заочный',
        ];
    }

    private $name;
    private $type;

    public function __construct($name, $type)
    {
        $this->name = $name;
        $this->type = $type;
    }
    public function getName()
    {
        return $this->name;
    }

    public function getType()
    {
        return $this->type;
    }
}

print_r(Student::getTypeList());

$student = new Student('Vasya Ivanov', Student::TYPE_OCHN);

echo $student->getType() . PHP_EOL;
```

</details>

<details> 
<summary> Пример работы со статическими данными </summary> 

```php
namespace lesson02\example1\demo26;

use InvalidArgumentException; 

class Student
{
    const TYPE_OCHN = 1; 
    const TYPE_ZAOCHN = 2; 

    public $firstName;
    public $lastName; 

    public function __construct($firstName, $lastName, $type){
        if(!array_key_exists($type, self::getTypeList())){
            throw new InvalidArgumentException();
        }

        $this->firstName = $firstName; 
        $this->lastName = $lastname; 
        $this->type = $type;
    }

    public static function getTypeList(){
        return [
            self::TYPE_OCHN => 'очн.', 
            self::TYPE_ZAOCHN => 'заочн.'
        ];
    }

    public function getType(){
        return $this->type; 
    }

    public function getValueType(){
        foreach($this->getTypeList() as $typeKey => $typeValue){
            if( $typeKey === $this->getType()){
                   return $typeValue;  
            }
        }
    }

    public function getFullName(){
        return $this->firstName . ' ' . $this->lastName . ' ' . $this->getValueType(); 
    }
}

$student = new Student('Andrey', 'Anuchkin', Student::TYPE_OCHN);

echo $student->getFullName(); 
```

</details>

<details> 
<summary> Вспомогательные конструкторы для класса с помощью статических методов </summary> 

```php
namespace lesson02\example1\demo27;

class Student
{
    const TYPE_OCHN = 1;
    const TYPE_ZAOCHN = 2;

    private $name;
    private $type;

    private function __construct($name, $type)
    {
        $this->name = $name;
        $this->type = $type;
    }

    public static function createOchn($name)
    {
        return new Student($name, self::TYPE_OCHN);
    }

    public static function createZaochn($name)
    {
        return new self($name, self::TYPE_ZAOCHN);
    }

    public function getName()
    {
        return $this->name;
    }

    public function isOchn()
    {
        return $this->type === self::TYPE_OCHN;
    }

    public function isZaochn()
    {
        return $this->type === self::TYPE_ZAOCHN;
    }
}

$student1 = new Student('Andrey', Student::TYPE_OCHN);

$student1 = Student::createOchn('Vasya Ivanov');
$student2 = Student::createZaochn('Petya Sidorov');

echo $student1->getName() . PHP_EOL;

if ($student1->isOchn()) {
    
}

echo $student2->getName() . PHP_EOL;
```

</details>

## Class StringHelper

 
<details> 
<summary> Обычные функции засунутые в класс </summary> 

```php
namespace lesson02\example3\demo03;

class StringHelper
{
    public static function toUppercase($string)
    {
        return mb_strtoupper($string, 'utf-8');
    }

    public static function toLowercase($string)
    {
        return mb_strtolower($string, 'utf-8');
    }
}

echo StringHelper::toUppercase('Vasya') . PHP_EOL; // VASYA
echo StringHelper::toLowercase('Vasya') . PHP_EOL; // vasya
```

</details>


<details> 
<summary> Создаем Объект </summary> 

```php
namespace lesson02\example3\demo03;

class StringHelper
{

	private $string; 

	public function __construct($string){
		$this->string = $string; 
	}

    public function toUppercase($string)
    {
        return mb_strtoupper($string, 'utf-8');
    }

    public function toLowercase($string)
    {
        return mb_strtolower($string, 'utf-8');
    }
}

echo $helper = new StringHelper('Вася'); 
```

</details>

## Class Discount

<details> 
<summary> static </summary> 

```php
class Discount
{
    public static function calcCost($cost)
    {
        if ($cost >= 1000) {
            return $cost * 0.95;
        } else {
            return $cost;
        }
    }
}

echo Discount::calcCost(850) . PHP_EOL;
echo Discount::calcCost(1100) . PHP_EOL;
```

</details>

<details> 
<summary> not static, object </summary> 

```php
namespace lesson02\example3\demo05;

class Discount
{
    public function calcCost($cost)
    {
        if ($cost >= 1000) {
            return $cost * 0.95;
        } else {
            return $cost;
        }
    }
}

$discount = new Discount();

echo $discount->calcCost(850) . PHP_EOL;
echo $discount->calcCost(1100) . PHP_EOL;
```

</details>

<details> 
<summary> object, with settings </summary> 

Используем 2 объекта с разными параметрами скидок. В то время как в статической ф-ии все жестко зашито. 

```php
class Discount
{
    public $limit;
    public $percent;

    public function calcCost($cost)
    {
        if ($cost >= $this->limit) {
            return $cost * (1 - $this->percent / 100);
        } else {
            return $cost;
        }
    }
}

$discount1 = new Discount();
$discount1->limit = 1000;
$discount1->percent = 5;

$discount2 = new Discount();
$discount2->limit = 2000;
$discount2->percent = 7;

echo $discount1->calcCost(1200) . PHP_EOL;
echo $discount2->calcCost(1200) . PHP_EOL;
```
или так
```php
class Discount
{
    private $limit;
    private $percent;

    public function __construct($limit, $percent)
    {
        $this->limit = $limit;
        $this->percent = $percent;
    }

    public function calcCost($cost)
    {
        if ($cost >= $this->limit) {
            return $cost * (1 - $this->percent / 100);
        } else {
            return $cost;
        }
    }
}

$discount1 = new Discount(1000, 5);
$discount2 = new Discount(2000, 7);

echo $discount1->calcCost(1200) . PHP_EOL;
echo $discount2->calcCost(1200) . PHP_EOL;

###################################
//По цепочке передаем расчитанную скидку...
$cost1 = $discount1->calcCost(1200);
echo $discount2->calcCost($cost1) . PHP_EOL;

echo $discount2->calcCost($discount1->calcCost(1200)) . PHP_EOL;
```

</details>

<details> 
<summary> anonymous function </summary> 

процедурный стиль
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

</details>
