- [Class Student, Class Repository](https://github.com/uniqcle/PHP/wiki/Examples-Of-Classes#class-student-class-repository)
- [Class StringHelper](https://github.com/uniqcle/PHP/wiki/Examples-Of-Classes#class-stringhelper)
- [Class Discount](https://github.com/uniqcle/php-practice/wiki/Examples-Of-Classes#class-discount)
- [Class StaffService](https://github.com/uniqcle/php-practice/wiki/Examples-Of-Classes#class-staffservice)

## Class Student, Class Repository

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

## Class StaffService

<details> 
<summary> Класс StaffService для работы со штатом. Найм сотрудника </summary> 

```php
class StaffService
{
    public function recruitEmployee($firstName, $lastName, $phoneCode, $phoneNumber, $addressCountry, $addressRegion, $addressCity, $addressStreet, $addressHouse)
    {
        // ...
    }
}

##############################

$service = new StaffService();

$service->recruitEmployee('Вася', 'Пупкин', 7, '9200000000', 'Россия', 'Липецкая обл.', 'г. Пушкин', 'ул. Ленина', 1);
```

</details>

<details> 
<summary> Параметры разбиваем на структурированным массивам. </summary> 

Поскольку параметров много и они никак не типизированы(можно перепутать). Лучше передавать массив. 
Опять же массивы лучше разбить по структурам.

```php
class StaffService
{
    public function recruitEmployee($name, $phone, $address)
    {
        $employee = [
            'id' => rand(10000, 99999),
            'name' => $name,
            'phone' => $phone,
            'address' => $address,
        ];
        $this->save($employee);
        return $employee;
    }

    private function save($employee)
    {
        $file = __DIR__ . '/data/employee_' . $employee['id'] . '.php';
        file_put_contents($file, '<?php return ' . var_export($employee, true) . ';');
    }
}

##############################

$service = new StaffService();

$name = [
    'first' => 'Вася',
    'last' => 'Пупкин',
];

$phone = [
    'code' => 7,
    'number' => '9200000000',
];

$address = [
    'country' => 'Россия',
    'region' => 'Липецкая обл.',
    'city' => 'г. Пушкин',
    'street' => 'ул. Ленина',
    'house' => 1,
];

$employee = $service->recruitEmployee($name, $phone, $address);

echo $employee['phone']['number'] . PHP_EOL;
```

</details>

<details> 
<summary> От массивов переходим к объектам </summary> 
Для того, чтобы IDE подсветила ошибку/опечатку

```php
class Name
{
    public $first;
    public $last;
}

class Phone
{
    public $code;
    public $number;
}

class Address
{
    public $country;
    public $region;
    public $city;
    public $street;
    public $house;
}

class Employee
{
    public $id;
    public $name;
    public $phone;
    public $address;
}

##############################

class StaffService
{
    public function recruitEmployee(Name $name, Phone $phone, Address $address)
    {
        $employee = new Employee();
        $employee->id = $this->generateId();
        $employee->name = $name;
        $employee->phone = $phone;
        $employee->address = $address;

        $this->save($employee);

        return $employee;
    }

    private function generateId()
    {
        return rand(10000, 99999);
    }

    private function save(Employee $employee) {
        // ...
    }
}

##############################

$name = new Name();
$name->first = 'Вася';
$name->last = 'Пупкин';

$phone = new Phone();
$phone->code = 7;
$phone->number = '9200000000';

$address = new Address();
$address->country = 'Россия';
$address->region = 'Липецкая обл.';
$address->city = 'г. Пушкин';
$address->street = 'ул. Ленина';
$address->house = 1;

$service = new StaffService();
$employee = $service->recruitEmployee($name, $phone, $address);

echo $employee->phone->number . PHP_EOL;

// Data Transfer Object DTO
```

</details>

<details> 
<summary> Добавляем конструкторы для добавочных классов </summary> 

```php
namespace lesson02\example3\demo12;

##############################

class Name
{
    public $first;
    public $last;

    public function __construct($first, $last)
    {
        $this->first = $first;
        $this->last = $last;
    }
}

class Phone
{
    public $code;
    public $number;
    public function __construct($code, $number) { }
}

class Address
{
    public $country;
    public $region;
    public $city;
    public $street;
    public $house;
    public function __construct($country, $region, $city, $street, $house) { }
}

class Employee
{
    public $id;
    public $name;
    public $phone;
    public $address;
    public function __construct($id, Name $name, Phone $phone, Address $address) { }
}

##############################

class StaffService
{
    public function recruitEmployee(Name $name, Phone $phone, Address $address)
    {
        $employee = new Employee($this->generateId(), $name, $phone, $address);
        $this->save($employee);
        return $employee;
    }
    private function generateId() { return rand(10000, 99999); }
    private function save(Employee $employee) {  }
}

##############################

$service = new StaffService();

$name = new Name('Вася', 'Пупкин');
$phone = new Phone(7, '9200000000');
$address = new Address('Россия', 'Липецкая обл.', 'г. Пушкин', 'ул. Ленина', 1);

$service->recruitEmployee($name, $phone, $address);

#=============================

$employee = $service->recruitEmployee(
    new Name('Вася', 'Пупкин'),
    new Phone(7, '9200000000'),
    new Address('Россия', 'Липецкая обл.', 'г. Пушкин', 'ул. Ленина', 1)
);

echo $employee->name->last . ' ' .  $employee->name->first . PHP_EOL;
```

</details>

<details> 
<summary> Делаем аттрибуты класса приватными и работаем через человекопонятные методы </summary> 

```php
namespace lesson02\example3\demo16;

##############################

class Name
{
    public $first;
    public $last;

    public function __construct($first, $last)
    {
        $this->first = $first;
        $this->last = $last;
    }

    public function getFull() {
        return $this->last . ' ' . $this->first;
    }
}

class Phone
{
    public $code;
    public $number;
    public function __construct($code, $number) { }
}

class Address
{
    public $country;
    public $region;
    public $city;
    public $street;
    public $house;
    public function __construct($country, $region, $city, $street, $house) { }
}

class Employee
{
    private $id;
    private $name;
    private $phone;
    private $address;

    public function __construct($id, Name $name, Phone $phone, Address $address) {
        $this->id = $id;
        $this->name = $name;
        $this->phone = $phone;
        $this->address = $address;
    }

    public function getId() { return $this->id; }
    public function getName() { return $this->name; }
    public function getPhone() { return $this->phone; }
    public function getAddress() { return $this->address; }

    public function rename(Name $name)
    {
        $this->name = $name;
    }

    public function changePhone(Phone $phone)
    {
        $this->phone = $phone;
    }

    public function changeAddress(Address $address)
    {
        $this->address = $address;
    }
}

##############################

class StaffService
{
    public function recruitEmployee(Name $name, Phone $phone, Address $address)
    {
        $employee = new Employee($this->generateId(), $name, $phone, $address);
        $this->save($employee);
        return $employee;
    }

    public function changeEmployeePhone($id, Phone $phone)
    {
        $employee = $this->find($id);
        $employee->changePhone($phone);
        $this->save($employee);
    }

    private function generateId() { return rand(10000, 99999); }
    private function find($id) { return null; }
    private function save(Employee $employee) {  }
}

##############################

$service = new StaffService();

$empoyee = $service->recruitEmployee(
    new Name('Вася', 'Пупкин'),
    new Phone(7, '9100000000'),
    new Address('Россия', 'Липецкая обл.', 'г. Пушкин', 'ул. Ленина', 1)
);

echo $empoyee->getName()->getFull();

#=============================

$service->changeEmployeePhone(5, new Phone(7, '9100000000'));

```

</details>

<details> 
<summary> Сложная структура Phones </summary> 

```php


class Name
{
    public $first;
    public $last;

    public function __construct($first, $last)
    {
        $this->first = $first;
        $this->last = $last;
    }

    public function getFull() {
        return $this->last . ' ' . $this->first;
    }
}

class Phone
{
    public $code;
    public $number;

    public function __construct($code, $number) {
        $this->code = $code;
        $this->number = $number;
    }

    public function isEqualTo(Phone $phone)
    {
        return $this->code == $phone->code && $this->number == $phone->number;
    }
}

class Address
{
    public $country;
    public $region;
    public $city;
    public $street;
    public $house;
    public function __construct($country, $region, $city, $street, $house) { }
}

class Employee
{
    private $id;
    private $name;
    private $phones = [];
    private $address;

    public function __construct($id, Name $name, array $phones, Address $address) {
        foreach ($phones as $phone) {
            if (!$phone instanceof Phone) {
                throw new \InvalidArgumentException('Incorrect phone.');
            }
        }
        $this->id = $id;
        $this->name = $name;
        $this->phones = $phones;
        $this->address = $address;
    }

    public function getId() { return $this->id; }
    public function getName() { return $this->name; }
    public function getPhones() { return $this->phones; }
    public function getAddress() { return $this->address; }

    public function rename(Name $name)
    {
        $this->name = $name;
    }

    public function addPhone(Phone $phone)
    {
        foreach ($this->phones as $item) {
            if ($item->isEqualTo($phone)) {
                throw new \Exception('Phone already exists.');
            }
        }
        $this->phones[] = $phone;
    }

    public function removePhone(Phone $phone)
    {
        foreach ($this->phones as $i => $item) {
            if ($item->isEqualTo($phone)) {
                unset($this->phones[$i]);
                return;
            }
        }
        throw new \Exception('Phone not found.');
    }

    public function changeAddress(Address $address)
    {
        $this->address = $address;
    }
}

##############################

class StaffService
{
    public function recruitEmployee(Name $name, Phone $phone, Address $address)
    {
        $employee = new Employee($this->generateId(), $name, [$phone], $address);
        $this->save($employee);
        return $employee;
    }

    public function addEmployeePhone($id, Phone $phone)
    {
        $employee = $this->find($id);
        $employee->addPhone($phone);
        $this->save($employee);
    }

    public function removeEmployeePhone($id, Phone $phone)
    {
        $employee = $this->find($id);
        $employee->removePhone($phone);
        $this->save($employee);
    }

    private function generateId() { return rand(10000, 99999); }
    private function find($id) { return null; }
    private function save(Employee $employee) {  }
}

##############################

$service = new StaffService();

$empoyee = $service->recruitEmployee(
    new Name('Вася', 'Пупкин'),
    new Phone(7, '92000000000'),
    new Address('Россия', 'Липецкая обл.', 'г. Пушкин', 'ул. Ленина', 1)
);

echo $empoyee->getName()->getFull();

#=============================

$service->addEmployeePhone(1, new Phone(7, '9100000000'));

```

</details>


<details> 
<summary> PhonesCollection </summary> 

```php
class Name
{
    public $first;
    public $last;

    public function __construct($first, $last)
    {
        $this->first = $first;
        $this->last = $last;
    }

    public function getFull() {
        return $this->last . ' ' . $this->first;
    }
}

class Phone
{
    public $code;
    public $number;

    public function __construct($code, $number) {
        $this->code = $code;
        $this->number = $number;
    }

    public function isEqualTo(Phone $phone)
    {
        return $this->code == $phone->code && $this->number == $phone->number;
    }
}

class PhonesCollection
{
    private $phones;

    public function __construct(array $phones) {
        foreach ($phones as $phone) {
            if (!$phone instanceof Phone) {
                throw new \InvalidArgumentException('Incorrect phone.');
            }
        }
        $this->phones = $phones;
    }

    public function add(Phone $phone)
    {
        foreach ($this->phones as $item) {
            if ($item->isEqualTo($phone)) {
                throw new \Exception('Phone already exists.');
            }
        }
        $this->phones[] = $phone;
    }

    public function remove(Phone $phone)
    {
        foreach ($this->phones as $i => $item) {
            if ($item->isEqualTo($phone)) {
                unset($this->phones[$i]);
                return;
            }
        }
        throw new \Exception('Phone not found.');
    }

    public function getAll()
    {
        return $this->phones;
    }
}

class Address
{
    public $country;
    public $region;
    public $city;
    public $street;
    public $house;
    public function __construct($country, $region, $city, $street, $house) { }
}

class Employee
{
    private $id;
    private $name;
    private $phones;
    private $address;

    public function __construct($id, Name $name, PhonesCollection $phones, Address $address) {
        $this->id = $id;
        $this->name = $name;
        $this->phones = $phones;
        $this->address = $address;
    }

    public function getId() { return $this->id; }
    public function getName() { return $this->name; }
    public function getPhones() { return $this->phones->getAll(); }
    public function getAddress() { return $this->address; }

    public function rename(Name $name)
    {
        $this->name = $name;
    }

    public function addPhone(Phone $phone)
    {
        $this->phones->add($phone);
    }

    public function removePhone(Phone $phone)
    {
        $this->phones->remove($phone);
    }

    public function changeAddress(Address $address)
    {
        $this->address = $address;
    }
}

##############################

class IdGenerator
{
    public function nextId() {
        return rand(10000, 99999);
    }
}

class EmployeeRepository
{
    public function find($id) { return null; }
    public function save(Employee $employee) {  }
}

class StaffService
{
    private $employeeRepository;
    private $idGenerator;

    public function __construct(EmployeeRepository $employeeRepository, IdGenerator $idGenerator) {
        $this->employeeRepository = $employeeRepository;
        $this->idGenerator = $idGenerator;
    }

    public function recruitEmployee(Name $name, Phone $phone, Address $address)
    {
        $employee = new Employee($this->idGenerator->nextId(), $name, new PhonesCollection([$phone]), $address);
        $this->employeeRepository->save($employee);
        return $employee;
    }

    public function addEmployeePhone($id, Phone $phone)
    {
        $employee = $this->employeeRepository->find($id);
        $employee->addPhone($phone);
        $this->employeeRepository->save($employee);
    }

    public function removeEmployeePhone($id, Phone $phone)
    {
        $employee = $this->employeeRepository->find($id);
        $employee->removePhone($phone);
        $this->employeeRepository->save($employee);
    }
}

##############################

$service = new StaffService(new EmployeeRepository(), new IdGenerator());

$empoyee = $service->recruitEmployee(
    new Name('Вася', 'Пупкин'),
    new Phone(7, '92000000000'),
    new Address('Россия', 'Липецкая обл.', 'г. Пушкин', 'ул. Ленина', 1)
);

echo $empoyee->getName()->getFull() . PHP_EOL;

$service->addEmployeePhone(5, new Phone(7, '910000000000'));

```

</details>