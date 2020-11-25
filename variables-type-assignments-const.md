* [Variables](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#variables)
  * [variables](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#variables)
  * [type assignment](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#type-assignment)
  * [ref variables](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#ref-variables)
  * [const](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#const)
* [Operations](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#operations)
  * [math operations](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#math-operations)
  * [string operations](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#string-operations)
  * [logic operations](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#logic-operations)
* [Operators](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#operators)
  * [```if/else```](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#if-else)
  * [```for```](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#for)
  * [```while```](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#while)
  * [```swhitch/case```](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#switch-case)
  * [```foreach```](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#foreach)
* [Arrays()](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#arrays-arrays-)

## Variables

### Variables Intro
```php
//Целое число
$x = 2147; 

echo $x; 
echo "$x"; 

echo '<br>';

echo PHP_INT_MAX;  //показывает какое целое число PHP сможет обработать

//Вывод большого объема текста
echo <<<HTML
<b>afdsfads</b>
<i>fadsfdfdsa</i>
HTML;

//Числа плавающей точкой DOUBLE. Вещественные числа
$d_1 = 1.4; 
$d_2 = 5.8e2; //5.8 * 10 во 2-й степени
$d_3 = 4.7e-2; //4.7 * 10 в -2 степени

echo "d_1 = $d_1, d_2 = $d_2, d_3 = $d_3";

//Строковые переменные
$s = 'строковая переменная'; 
echo $s; 

//Булевый тип
$b_0 = false; 
$b_1 = true;

echo "b_0 = $b_0, b_1 = $b_1";

//Null объект. Переменная существует, то там ничего нет. Это не 0.
$obj = null; 
 
/* Array, Objects, Resources, Callable */
```

### Type Assignment

```php
//Проверяет существует ли переменная
echo isset($a); 

// Проверяет пуста ли переменная
empty($a);  

//Показывает какого типа переменная
echo gettype($b); 

//Преобразование одного типа в другой
$a = (double)$a; 

$str1 = '34324234'; 
$str2 = (int)$str1; 

//Проверяет является ли переменная определенного типа и выдает true или false
$str = "строковая переменная555";
echo "Переменная $str - это строковая?".is_string($str);  
is_int($a) //Проверяет является ли переменная числом
echo is_double($a); 
echo is_bool($c); 
is_numeric($d); //является хоть к-л числом. Int, double

//Удаление переменной
unset($x);
```

### Ref Variables

```php
# Жесткие ссылки
$a = 11; 
$b = & $a; 
echo $b; 

#Символические ссылки.
$a = 3; 
$b = 'a'; 
echo $$b; 

#Ссылки на объекты
```

### Const

```php
__LINE__ 	Текущий номер строки в файле.
__FILE__ 	Полный путь и имя текущего файла, в котором вызывается константа.
__DIR__ 	PHP 5.3.0. Директория файла, в котором используется константа. То же самое что dirname(__FILE__). Не имеет слэша в конце, кроме корневой директории.
__FUNCTION__ 	Имя функции.
__CLASS__ 	Имя класса. Это имя содержит название пространства имен, в котором класс был объявлен (например, Foo\Bar). Также работает в трейтах. При использовании в методах трейтов является именем класса, в котором эти методы используется.
__TRAIT__ 	PHP 5.4.0. Имя трейта. Это имя содержит название пространства имен, в котором трейт был объявлен (например, Foo\Bar).
__METHOD__ 	Имя метода класса.
__NAMESPACE__ 	PHP 5.3.0. Имя текущего пространства имен.
ClassName::class 	PHP 5.5.0. Полное имя класса (с указанием пространства имен). Также смотрите ::class.

//Определение константы
define('COLOR', '#c00');

//Для классов
const WIDTH = 100; 
const HEIGHT = 60; 
const FONT_SIZE = 16; 
const LENGTH = 4; 
const BG_LENGTH = 30; 
const FONT = 'fonts/times.ttf';


//Вывод константы 
echo COLOR; 
//проверяет, существет ли заданная константа. Выводит true или false
echo defined('COLOR'); //аналог isset($a)

//Встроенные константы в PHP
echo __FILE__; //Выводит путь к заданному файлу
echo PHP_VERSION // Выводит версию PHP

define ("BASE_URL", "http://www.yandex.ru"); 
<img src = '<?php echo BASE_URL ?>/images/pic.png'>
```

## Operations

### Math Operations 

```php
$z = $x + $y; //сумма
$z = $x - $y; //разность
$z = $x * $y; //произведение
$z = $x / $y; //деление
$z = $x % $y; //остаток от деления
$z = pow($x, $y); //x в степени y
$z = pow($x, 0.5); //квадратный корень из x
$z = pow($x, 0.5); //кубический корень
$x++; //$x += 1; $x = $x +1; Инкремент
$x --; //$x -= 1; $x = $x - 1; Дикремент
```

### String Operations

```php
 //Операция конкатенация
echo $str1.' '.$str2; 
$str = $h.$age; 
 
$log = date('Y-m-d H:i:s');
$log.= $_SERVER['REMOTE_ADDR']; 
или 
$log = date('Y-m-d H:i:s').$_SERVER['

//Извлечение символа по порядковому номеру
echo $str1[3]; 

//В одинарных кавычках ничего не обрабатывается. Выведет $str.
echo '$str1'; 

//В двойных кавычках выведет исходную строку
echo "$str2"; 

//Подстановка элемента в строке {}
echo "Тут будет моя строка: {$str1}N"; 

//Экранирование \
echo 'Экранирование элемента \*'
```

### Logic Operations

```php
$x = 10; 
$y = 0; 

//Операции сравнения
$b_1 = $x >= 10; //boolean 
$b_2 = $y == 0; 

//Операция отрицания ! меняет true на false и наоборот.
$b_1 = true; 
$b_2 = false; 

echo !$b_2; 

/*Логическое сочетание ИЛИ. ||. Возвращает true, если хоть один true
0 + 0 = 0(false);
0 + 1 = 1(true); 
1 + 0 = 1 (true); 
1 + 1 = 2(true); 
*/
echo ($b_1 || $b_2); 

/*Логическое умножение. && или AND
0 * 0 = 0 (false); 
0 * 1 = 0 (false); 
1 * 0 = 0 (false); 
1 * 1 = 1 (true); 
*/
echo ($b_1 AND $b_2); 

/*ИСКЛЮЧАЮЩЕЕ ИЛИ.xor. Если 2 операнда разные - true. Если одниковые - true
0 или 1 = true; 
1 или 1 = false;  
0 или 0 = false; 
*/
echo ($b_1 XOR $b_2); 
echo '<br>'; 
echo (!($b_1 && $b_2) XOR (!$b_1 || $x < 10)); 
/*1  0
true*/

// Проверка на эквивалентность
$x = 5; 
$y = '5'; 
echo ($x == $y); //Проверка на равенство. Вернет true
echo ($x === $y); //Проверка на эквивалентность. Вернет false/
echo ($x === (int)$y); //После преобразования. Вернет true
```

## Operators

### ```if-else```

```php
//Оператор if-else
if($x < 10){
	echo 'x меньше 10'; 
} 
else {
	echo 'x больше 10'; 
}

// Оператор elseif
if($x < 7){
	echo 'x меньше 7'; 
}
elseif($x > 7){
	echo 'x больше 7';
}
else{
	echo 'x равно 7';
}

//Тернарный оператор
if(isset($_GET['operat'])){
		$get = htmlspecialchars($_GET['operat']); 
	}
	/* более компактно
	$operat = (isset($_GET['operat']))? $_GET['operat']:false; 
	
	$operat = $_GET['operat']??false; в PHP7 
	*/

$lamp = 0; 
if($lamp){
	echo 'Лампочка включена'; 
}
else {
	echo 'Лампочка отключена'; 
}
echo ($lamp) ? 'Включен' : 'Выключен';
```

> Краткая запись:

```if ( $a < 0 ) echo "число отрицательное" :  echo "число положительное";```

> Еще вариант краткой записи, с помещением краткого условия внутрь конструкции echo:

```echo 'Число '.($a < 0 ? 'отрицательное' : 'положительное');```


### ```for```

```php
For(инициализация; условие; делай после прохода){
…
}

for($i = 0, $sum = 0; $i <= 100; $i++){
 	$sum = $sum + $i; 
 }
 echo $sum;
```

Конструкция ```for(;;)``` – бесконечный цикл

### ```while```

Пока условие верно – то делай

```
While (условие){
…
}

do{
…
}
While (); 
```

### ```switch-case```

```php
Switch (выражение)
{
Case значение 1:
Действие
Break; 
Case значение 2:
Действие
Break; 
…
Case значение N:
Действие
Break; 
} 
```

```
$sposob = "Банк"; 

switch($sposob)
{
	case "Почта":
	echo "Вы собрались оплатить Почтой<br>"; 
	break; 

	case "Банк":
	echo "Вы собрались оплатить Банковским переводом"; 
	break; 

	case "Western Union": 
	echo "Вы собрались оплатить Western Union";
	break; 

	default:
	echo "выбирите способ оплаты"; 
	break; 
}


$x = true; 
if(gettype($x) == 'integer') echo 'Целое число';
elseif(gettype($x) == 'string') echo 'Строка'; 
elseif(gettype($x) == 'boolean') echo 'Булевый тип'; 
else echo 'Неизвестный тип';  

switch(gettype($x)){
	case 'string': {
		echo 'Строка';
		...
		break;  
	}
	case 'integer': {
		echo 'Целое число'; 
		...
		break; 
	}
	default: {
		echo 'Неизвестный тип'; 
		...
	}
}
```

### ```foreach```

```php
foreach($num as [$key => ] $items){
…
}
```
```
Вывод элементов массива:

$num = [a, b, c, d, e];

 foreach($num as $item)
 {
 	echo $item; 
 }


$num = [a, b, c, d, e];

 foreach($num as $key => $item)
 {
 	echo "Элемент с ключом $key - $item <br>"; 
 }


foreach($people as $item)
{
	echo $item["name"];
}


foreach ($people as item):
	echo $item["name"]; 
endforeach;
```

## Arrays ```arrays()```, ```[]```

Назначение одномерного массива(Список):

```php 
//1 способ:
$name[] = "Андрей"; 
$name[1] = "Инна"; 
$name[2] = "Кирилл"; 
$name[3] = "Ксеня"; 
$name[4] = "Ирина";

//Присвоение идет с 0.
$name[] = "Андрей"; 
$name[] = "Инна"; 
$name[] = "Кирилл"; 
$name[] = "Ксеня"; 
$name[] = "Ирина";


//2 способ:
$name = array(0=>"Андрей", 1=>"Инна", 2 => "Кирилл", 3 => "Ксеня", 4 => "Ирина");

$name = array("Андрей", "Инна", "Кирилл", "Ксеня", "Ирина",true, 3);

//3 способ:
$numbers = [1, 2, 3, 4, 5];  

print_r($numbers); вывод массива
count($arr) подсчет элементов в массиве
```

Назначение ассоциативного массива

Индексы текстовые

```php 
//1-й вариант:
$name["USA"] = "Washington"; 
$name["Russia"] = "Moscow"; 
$name["Japan"] = "Tokyo"; 
$name["Germany"] = "Berlin"; 

/*вызов элемента массива*/
echo $name["Germany"];

//2-й вариант:
$capital = array("USA" => "Washington", "Russia" =>"Moscow", "Germany" => "Berlin"); 
echo $capital["Russia"];

//2 вывода пристыковка и в кавычках
echo "Столица США ".$capital["USA"]." Население ".$naselenie["USA"]; 
echo "Столица России $capital[Russia], а население $naselenie[Russia]"; 
```

Многомерные массивы

```php
$auto = array(
	"bmw" => array("color" => "red", "year" => "2008", "pr" => "200 000"), 
	"audi" => array("color" => "blue", "year" => "2007", "pr" => "300 000"),
	"kia" => array("color" => "green", "year" => "2006", "pr" => "180 000")

	); 

echo "<br>"; 
echo $auto["bmw"]["year"];

$people = array(
	"man1" => array("name" => "Андрей", "surname" => "Анучкин"), 
	"man2" => array("name" => "Инна", "surname" =>"Динкелаккер"), 
	"man3" => array("name" => "Кирилл", "surname" => "Анучкин")	
	); 
echo $people["man1"]["name"];

//Вывод элементов в ассоциативном массиве
$arr = [
	0 => ['name' => 'Andrey', 'age' => 33],
	1 => ['name' => 'Ksenya', 'age' => 29],
	2 => ['name' => 'Inna', 'age' => 30],
	3 => ['name' => 'Kirill', 'age' => 2]
]; 

foreach($arr as $key => $item):
	echo $item['name']." - ".$item['age']."<br>";
endforeach; 

//Вывод элементов в многомерном массиве.
$arr1 = [
	[3,4], 
	[5,6],
	[7,8]
]; 
for($i = 0; $i < count($arr1); $i++){
	for($j = 0; $j < count($arr1[$i]); $j ++){
		echo $arr1[$i][$j]; 
	}
}
```