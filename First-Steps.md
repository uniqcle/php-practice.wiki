### Цикл работы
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
