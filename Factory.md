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

<details>
<summary>Class Student, Class Repository</summary>

#### Процедурный стиль

<details> 
<summary> Текстовый файл, из кот. будем читать </summary> 

```php
Pupkin;Vasya;1990-01-12
Ivanov;Petya;1992-05-10
Petrov;Ilya;1980-10-01
Sidorov;Andrey;1981-05-01
```

</details>

<details> 
<summary> Простое чтение из файла и вывод </summary> 

```php
namespace lesson02\example2\demo00;

$rows = file(__DIR__ . '/list.txt');

foreach ($rows as $row) {
    $values = array_map('trim', explode(';', $row));
    echo $values[0] . ' ' . $values[1] . ' ' . $values[2] . PHP_EOL;
}
```

</details>

<details> 
<summary> Вводим дополнительную структуру данных </summary> 

```php
namespace lesson02\example2\demo01;

$rows = file(__DIR__ . '/list.txt');

$students = [];

foreach ($rows as $row) {
    $values = array_map('trim', explode(';', $row));
    $students[] = [
        'lastName' => $values[0],
        'firstName' => $values[1],
        'birthDate' =>$values[2],
    ];
}

foreach ($students as $student) {
    echo $student['lastName'] . ' ' . $student['firstName'] . ' ' . $student['birthDate'] . PHP_EOL;
}
```

</details>

<details> 
<summary> Добавляем функцию. Загрузка из файла и возвращение массива students </summary> 

```php
namespace lesson02\example2\demo02;

function loadStudentsFromTxt($file)
{
    $rows = file($file);
    $students = [];
    foreach ($rows as $row) {
        $values = array_map('trim', explode(';', $row));
        $students[] = [
            'lastName' => $values[0],
            'firstName' => $values[1],
            'birthDate' => $values[2],
        ];
    }
    return $students;
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$students = loadStudentsFromTxt($file);

foreach ($students as $student) {
    echo $student['lastName'] . ' ' . $student['firstName'] . ' ' . $student['birthDate'] . PHP_EOL;
}

// ============================================
```

</details>

<details> 
<summary> Добавляем доп. функции обработки массивов </summary> 

```php
namespace lesson02\example2\demo04;

function loadStudentsFromTxt($file) {
    $rows = file($file);
    $students = [];
    foreach ($rows as $row) {
        $values = array_map('trim', explode(';', $row));
        $students[] = [
            'lastName' => $values[0],
            'firstName' => $values[1],
            'birthDate' => $values[2],
        ];
    }
    return $students;
}

function getFullName($student) {
    return $student['lastName'] . ' ' . $student['firstName'];
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$students = loadStudentsFromTxt($file);

foreach ($students as $student) {
    echo getFullName($student) . ' ' . $student['birthDate'] . PHP_EOL;
}

// ============================================
```

</details>

#### Стиль ООП

<details> 
<summary> Начинаем вместо массива использовать класс Student </summary> 

```php
namespace lesson02\example2\demo06;

// Rewrited loading

class Student
{
    public $firstName;
    public $lastName;
    public $birthDate;

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

function loadStudentsFromTxt($file) {
    $rows = file($file);
    $students = [];
    foreach ($rows as $row) {
        $values = array_map('trim', explode(';', $row));
        $student = new Student();
        $student->lastName = $values[0];
        $student->firstName = $values[1];
        $student->birthDate = $values[2];
        $students[] = $student;
    }
    return $students;
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$students = loadStudentsFromTxt($file);

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

// ============================================
```

</details>

<details> 
<summary> Добавляем конструктор для проверки добавляемых параметров </summary> 

```php
namespace lesson02\example2\demo07;

// Added constructor

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

function loadStudentsFromTxt($file) {
    $rows = file($file);
    $students = [];
    foreach ($rows as $row) {
        $values = array_map('trim', explode(';', $row));
        $students[] = new Student($values[0], $values[1], $values[2]);
    }
    return $students;
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$students = loadStudentsFromTxt($file);

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

// ============================================
```

</details>

<details> 
<summary> Добавляем функцию записи в файл </summary> 

```php
namespace lesson02\example2\demo08;

// Added constructor

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

function loadStudentsFromTxt($file) {
    $rows = file($file);
    $students = [];
    foreach ($rows as $row) {
        $values = array_map('trim', explode(';', $row));
        $students[] = new Student($values[0], $values[1], $values[2]);
    }
    return $students;
}

function saveStudentsToTxt(array $students, $file) {
    $rows = [];
    foreach ($students as $student) {
        $rows[] = implode(';', [
            $student->lastName,
            $student->firstName,
            $student->birthDate,
        ]);
    }
    file_put_contents($file, implode(PHP_EOL, $rows));
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$students = loadStudentsFromTxt($file);

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

saveStudentsToTxt($students, $file);

// ============================================
```

</details>

<details> 
<summary> Переносим ф-ии работы с файлами в класс и делаем их статическими.  </summary> 

Им не нужен экземпляр класса. Работают сами по себе. 


```php
namespace lesson02\example2\demo09;

// Load

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }

    public static function loadFromTxt($file) {
        $rows = file($file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            $students[] = new Student($values[0], $values[1], $values[2]);
        }
        return $students;
    }

    public static function saveToTxt($students, $file) {
        $rows = [];
        foreach ($students as $student) {
            $rows[] = implode(';', [
                $student->lastName,
                $student->firstName,
                $student->birthDate,
            ]);
        }
        file_put_contents($file, implode(PHP_EOL, $rows));
    }
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$students = Student::loadFromTxt($file);

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

Student::saveToTxt($students, $file);

// ============================================
```

</details>

<details> 
<summary> Добавляем класс StudentRepository </summary> 

```php
namespace lesson02\example2\demo10;

// Added repository

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

class StudentRepository
{
    public function findAll($file) {
        $rows = file($file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            $students[] = new Student($values[0], $values[1], $values[2]);
        }
        return $students;
    }

    public function saveAll(array $students, $file) {
        $rows = [];
        foreach ($students as $student) {
            $rows[] = implode(';', [
                $student->lastName,
                $student->firstName,
                $student->birthDate,
            ]);
        }
        file_put_contents($file, implode(PHP_EOL, $rows));
    }
}

// ============================================

$file = __DIR__ . '/list.txt';

// --------------------------------------------

$studentRepository = new StudentRepository();

$students = $studentRepository->findAll($file);

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

$studentRepository->saveAll($students, $file);

// ============================================
```

</details>

<details> 
<summary> Имя файла, с кот. работаем прячем в класс StudentRepository </summary> 

```php
namespace lesson02\example2\demo11;

// Refactored repository

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

class StudentRepository
{
    private $file;

    public function __construct($file) {
        $this->file = $file;
    }

    public function findAll() {
        $rows = file($this->file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            $students[] = new Student($values[0], $values[1], $values[2]);
        }
        return $students;
    }

    public function saveAll($students) {
        $rows = [];
        foreach ($students as $student) {
            $rows[] = implode(';', [
                $student->lastName,
                $student->firstName,
                $student->birthDate,
            ]);
        }
        file_put_contents($this->file, implode(PHP_EOL, $rows));
    }
}

// ============================================

$studentRepository = new StudentRepository(__DIR__ . '/list.txt');

// --------------------------------------------

$students = $studentRepository->findAll();

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

$studentRepository->saveAll($students);

// ============================================
```

</details>

<details> 
<summary> Добавление XMLStudentRepository. Инициализация настроек приложения. </summary> 

Выбор когда какой репозиторий будет использоваться.

```php
namespace lesson02\example2\demo13;

// XML repository

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

class TXTStudentRepository
{
    private $file;

    public function __construct($file) {
        $this->file = $file;
    }

    public function findAll() {
        $rows = file($this->file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            $students[] = new Student($values[0], $values[1], new \DateTime($values[2]));
        }
        return $students;
    }

    public function findAllByBirthDate($date)
    {
        $rows = file($this->file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            if ($values[2] == $date) {
                $students[] = new Student($values[0], $values[1], $values[2]);
            }
        }
        return $students;
    }
}

class XMLStudentRepository
{
    private $file;

    public function __construct($file) {
        $this->file = $file;
    }

    public function findAll() {
        $rows = simplexml_load_file($this->file);
        $students = [];
        foreach ($rows->student as $row) {
            $students[] = new Student($row->lastName, $row->firstName, $row->birthDate);
        }
        return $students;
    }
}

 // ============================================
// Инициализация приложения
// ============================================

$type = 'xml';
$file = __DIR__ . '/list.xml';


switch ($type) {
  case 'txt':
        $studentRepository = new TXTStudentRepository($file);
        break;
  case 'xml':
        $studentRepository = new XMLStudentRepository($file);
        break;
  default:
        die('Incorrect type ' . $type);
}

 // ============================================
// Рабочий код
// ============================================

$students = $studentRepository->findAll('1981-05-01');

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}
```

</details>

<details> 
<summary> Добавляем класс RepositoryFactory для инициализации выбора репозиотория </summary> 

```php
namespace lesson02\example2\demo13;

// XML repository

class Student
{
    public $lastName;
    public $firstName;
    public $birthDate;

    public function __construct($lastName, $firstName, $birthDate) {
        $this->lastName = $lastName;
        $this->firstName = $firstName;
        $this->birthDate = $birthDate;
    }

    public function getFullName() {
        return $this->lastName . ' ' . $this->firstName;
    }
}

class TXTStudentRepository
{
    private $file;

    public function __construct($file) {
        $this->file = $file;
    }

    public function findAll() {
        $rows = file($this->file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            $students[] = new Student($values[0], $values[1], new \DateTime($values[2]));
        }
        return $students;
    }

    public function findAllByBirthDate($date)
    {
        $rows = file($this->file);
        $students = [];
        foreach ($rows as $row) {
            $values = array_map('trim', explode(';', $row));
            if ($values[2] == $date) {
                $students[] = new Student($values[0], $values[1], $values[2]);
            }
        }
        return $students;
    }
}

class XMLStudentRepository
{
    private $file;

    public function __construct($file) {
        $this->file = $file;
    }

    public function findAll() {
        $rows = simplexml_load_file($this->file);
        $students = [];
        foreach ($rows->student as $row) {
            $students[] = new Student($row->lastName, $row->firstName, $row->birthDate);
        }
        return $students;
    }
}

class RepositoryFactory
{
    public static function create($type, $file)
    {
        switch ($type) {
            case 'txt':
                $studentRepository = new TXTStudentRepository($file);
                break;
            case 'xml':
                $studentRepository = new XMLStudentRepository($file);
                break;
            default:
                die('Incorrect type ' . $type);
        }
        return $studentRepository;
    }
}

// ============================================

$type = 'xml';
$file = __DIR__ . '/list.xml';

$studentRepository = RepositoryFactory::create($type, $file);

###############################################

$students = $studentRepository->findAllByBirthDate('1990-12-21');

foreach ($students as $student) {
    echo $student->getFullName() . ' ' . $student->birthDate . PHP_EOL;
}

// ============================================
```

</details>

</details>

## Abstract Factory