- [Class Student, Class Repository](https://github.com/uniqcle/PHP/wiki/Examples-Of-Classes#class-student-class-repository)
- [Class StaffService](https://github.com/uniqcle/php-practice/wiki/Examples-Of-Classes#class-staffservice)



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