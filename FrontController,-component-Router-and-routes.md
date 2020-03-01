<details> 
<summary> Структура папок </summary> 

```
- index.php
- .htaccess

- components
-- Router.php

- config
-- routes.php

- controllers
-- ArticleController.php 
-- NewController.php 
-- ProductController.php 

- models

- views
```

</details>

```.htaccess```
```php
AddDefaultCharset utf-8

RewriteEngine on
RewriteBase /
RewriteRule ^(.*)$ index.php
```

```index.php```
```php
<?php 
// Front Controller 

// 1. Общие настройки, кот. касаются сайта в целом
ini_set('display_errors', 1);
error_reporting(E_ALL);

// 2. Подключение файлов системы
define('ROOT', dirname(__FILE__)); // полный путь к файлу на диске
require_once(ROOT.'/components/Router.php'); 

// 3. Установка соединения с БД

// 4. Вызов Router
$router = new Router(); 
$router->run(); 
```
```Router.php```
```php
<?php 
class Router {

	private $routes; // Массив, в кот. хранятся маршруты. 

	public function __construct(){
		$routesPath = ROOT.'/config/routes.php'; 
		$this->routes = include($routesPath);
	}

	// Получаем строку запроса
	public function getURI(){
		if(!empty($_SERVER['REQUEST_URI'])){
			return trim($_SERVER['REQUEST_URI'], '/'); 
		}
	}

	public function run(){  // принимает управление от FrontController

		// Получить строку запроса
		$url = $this->getURI(); 

		// Проверить наличие такого запроса в routes.php
		foreach($this->routes as $uriPattern => $path){
			// Сравниваем $uriPattern и $path
			if(preg_match("~$uriPattern~", $url)){
				
				// Если есть совпадения, определить какой контроллер
				// и action обработает запрос
				$segments = explode('/', $path); 

				$controllerName = array_shift($segments).'Controller'; 

				$controllerName = ucfirst($controllerName); 

				$actionName = 'action'.ucfirst(array_shift($segments)); 

				// Подключить файл класса контроллера
				$controllerFile = ROOT.'/controllers/'.$controllerName.'.php'; 
				 
				if(file_exists($controllerFile)){
					include_once($controllerFile);

					// Создать объект, вызвать метод
					$controllerObj = new $controllerName; 
					$result = $controllerObj->$actionName(); 

					if($result != null){
						break; 
					}
				}

			}
		}

		

		

		
	}
}
```
```routes.php```
```php
<?php 
return array(
	'news' => 'news/index', 
	'products' => 'product/list'
);
```
```NewsController.php```
```php
<?php 

class NewsController {

	public function actionIndex(){
		echo 'testing'; 

		return true; 
	}
}
```
```ProductController.php```
```php
<?php 

class ProductController {

	public function actionIndex(){

		return true; 
	}
}
```

