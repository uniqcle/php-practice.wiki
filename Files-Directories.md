```php
//Открытие файла. Также указывается какой режим
$handler = fopen('a.txt', 'a+' ); 
...
//Закрытие файла
fclose($handler);
```
Режимы
```php
w – файл открывается только для записи
w+ – файл открывается только для записи
```

Чтение из файла
```php
// Считывание файла. Передается дескриптор и сколько символов считать
echo fread($handler, 5); 

// Если необходимо считать большой файл
$count = 1000; 
$str = ''; 
while(!feof($handler)){
	$str.=fread($handler, $count); 
}
echo $str;

//Передаем позицию курсора. Ставим курсор в начало файла.
fseek($handler, 0);

//Также при выводе больших файлов. Передаем функцию размера файла. 
echo fread($handler, filesize('a.txt'));
```

Запись в файл
```php
//Запись в файл
fwrite($handler, 'New string');
```
Сокращенная запись
```php
//file_get_contents() Возвращает все содержимое файла целиком. 
$str = file_get_contents('a.txt'); 

//Позволяет записывать в файл. Предыдущее содержимое перезаписывается.  
$str = file_put_contents('a.txt', 'New string'); 

//Позволяет записывать в конец файла.  
$str = file_put_contents('a.txt', file_get_contents('a.txt').'New string');

//Флаг FILE_APPEND позволяет добавлять к концу файла. 
file_put_contents(__DIR__.'/text.txt', 'Hello world', FILE_APPEND); 

//Создание временного файла, который удалится после выполнения скрипта. 
$handler = tmpfile();
fwrite($handler, 'New string');
fseek($handler, 0); 
echo fread($handler, 5);  

//Копирование файла. Параметры - искходный файл - и новый файл
copy('a.txt', 'c.txt'); 

//Переименование файла
rename('old.txt', 'new.txt'); 

//Удаление файла
unlink('file.txt');

//Создание временного файла, который удалится после выполнения скрипта. 
$handler = tmpfile();
fwrite($handler, 'New string');
fseek($handler, 0); 
echo fread($handler, 5);  

//file_exists(путь_к_файлу).Проверяет есть ли такой файл. Желательно выполнять перед тем, как что-то делать с файлом. 
if(file_exists(__DIR__.'/text.txt')){
	echo 'Файл существует'; 
}

//is_readable(ПУТЬ_К_ФАЙЛУ)проверяет существует ли файл и есть ли права на чтение.
if(is_readable(__DIR__.'/text.txt')){
	echo 'Файл существует и есть права на него. '; 
}

//File(ПУТЬ_К_ФАЙЛУ) преобразует в файл в массив построчно. Берет файл и делает из него массив. 

//Readfile ничего не делает, а целиком бросает пользователю. 
readfile(__DIR__.'/text.txt');  
```
Перемещение по файлу
```php
$position = ftell($file); - возвращает позицию курсора. При только что открытом файле – всегда 0; 
//Rewind($file); переводит курсор опять на нулевую позицию. 
//Feof – сообщает дошли мы до конца файла или нет. 
if(feof($file)){
…	
}
```
 Массив $_FILES
```php
$_FILES['userfile']['name'] - оригинальное имя файла, такое, каким его видел пользователь, выбирая файл; 
$_FILES['userfile']['type'] - mime/type файла, к примеру, может быть image/gif; это поле полезно сохранить, если Вы хотите предоставлять интерфейс для скачивания загруженных файлов; 
$_FILES['userfile']['size'] - размер загруженного файла; 
$_FILES['userfile']['tmp_name'] - полный путь к временному файлу на диске; 
$_FILES['userfile']['error'] - Начиная с версии 4.2.0, содержит код ошибки, который равен 0, если операция прошла успешно. 

//Пример. Загрузка изображений.
  if(isset($_POST['upload'])){
    //Создаем список расширений, которые не нужно загружать
    $blacklist = ['.php', '.phtml', '.php3', '.php4','.html', '.htm']; 
    
    //Проверка имеется ли в имени файла, который передается расширения из blacklist
    foreach($blacklist as $item){
      if(preg_match("/$item$/", $_FILES['file']['name'])) exit ('Расширение файла не подходит'); 
    }
    //Получаем тип изображения
    $type = getimagesize($_FILES['file']['tmp_name']); 
    //Если получили тип и он равен одному из png, jpeg, jpg
    if($type && ($type['mime'] !== 'image/png' || $type['mime'] == 'image/jpg' || $type['mime'] == 'image/jpeg')){
    //Далее проверяем на объем файла
      if($_FILES['file']['size'] < 1024 * 1000){
          //Создаем папку images, куда будем переносить + имя файла
          $upload = 'images/'.$_FILES['file']['name']; 
          
          //Перемещаем
          if(move_uploaded_file($_FILES['file']['tmp_name'], $upload)){
            echo 'Файл успешно загружен!'; 
          }
          else echo 'Ошибка при загрузке'; 
      }
    }
    else exit('Тип файла не подходит!');   
  }
```