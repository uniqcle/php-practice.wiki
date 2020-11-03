* [variables](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#variables)
* [type assignment](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#type-assignment)
* [ref variables](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#ref-variables)
* [const](https://github.com/uniqcle/php-practice/wiki/variables-type-assignments-const#const)

## Variables 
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

## Type Assignment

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

## Ref Variables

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

## Const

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
