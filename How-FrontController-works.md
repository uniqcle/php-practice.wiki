Запрос ```.com/news/``` -> ```Front Controller```

Front Controller выполняет следующее
- Общие настройки. Вкл/выкл. ошибок, установка const
- Подключение файлов системы
- Установка с БД
- Начало работы компонента Router
  - Анализ запроса и определение контролллера, кот. будет обрабатывать этот запрос. 
  - Подключение файла с классом контроллера. 
  - Передача управление контроллеру. Например, ```newsController```
  - Выполнение разных действий ```actionList```, ```actionView()```, ```actionArchiveList()```
- Использование роутов, кот. содержатся в отдельном файле. 

```php 
news/list -> news/list
news/archive -> news/archiveList
```

В роуте каждой строки запроса соответствует путь к экшену. **nameController/action**

Запрос ```.com/news/archive``` -> ```FrontController-Router``` -> Роутс ```news/archive``` -> NewsController ```actionArchiveList()```

- Из контроллера обращаемся к модели. Из модели получаем данные. Далее можно обратиться к представлению. Оно организует визуализацию. 

## Regular Expressions

```preg_match($pattern, $subj, [$matches])``` Выполняет проверку на соответствие регулярному выражению

```php
preg_match('/(a)(b)*(c)/', 'ac', $matches);
var_dump($matches);
```


```preg_replace($pattern, $repl, $subj)``` Выполняет поиск и замену по регулярному выражению
```php
$string = "01-03-2020"; 

$pattern = "/([0-9]{2})-([0-9]{2})-([0-9]{4})/"; 

$replacement = ' Год ${3}, месяц ${2}, день ${1}'; 

echo preg_replace($pattern, $replacement, $string);

// Год 2020, месяц 03, день 01
```
