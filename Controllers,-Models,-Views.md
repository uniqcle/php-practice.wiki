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
include_once ROOT.'/components/DB.php'; 


// 4. Вызов Router
$router = new Router(); 
$router->run(); 
```
```/components/Router.php```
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

			$internalUrl = preg_replace("~$uriPattern~", $path, $url);

		
			// Если есть совпадения, определить какой контроллер,
			// action и параметры
			$segments = explode('/', $internalUrl); 

			$controllerName = array_shift($segments).'Controller'; 

			$controllerName = ucfirst($controllerName); 

			$actionName = 'action'.ucfirst(array_shift($segments)); 

			$params = $segments; 

			// Подключить файл класса контроллера
			$controllerFile = ROOT.'/controllers/'.$controllerName.'.php'; 
			 
			if(file_exists($controllerFile)){
				include_once($controllerFile);

				// Создать объект, вызвать метод
				$controllerObj = new $controllerName; 

				// $result = $controllerObj->$actionName($params); 
				$result = call_user_func_array(array($controllerObj, $actionName), $params);

				if($result != null){
					break; 
				}
			}

		}
	}

	}
}
```
```/config/routes.php```
```php
<?php 
return array(
	'news/([a-z]+)/([0-9]+)' => 'news/view/$1/$2',
	'news' => 'news/index', 
	'products' => 'product/list'
);
```
```/controllers/NewsController.php```
```php
<?php 
include_once ROOT.'/models/News.php'; 

class NewsController {

	public function actionIndex(){
		$newsItems = []; 

		$newsItems = News::getElements();

		require_once(ROOT.'/views/news/index.php');

		return true; 
	}

	public function actionView($category, $id){
		
		$newsItem = News::getElementById($id);

		print_r($newsItem); 

		return true; 
	}
}
```
```/models/News.php```
```php
<?php 

class News
{
	public static function getElements(){
		//Запрос к БД
		
		/*
		$host = 'localhost'; 
		$dbname = 'php-practice'; 
		$user = 'root'; 
		$password = ''; 

		$db = new PDO("mysql:host=$host;dbname=$dbname", $user, $password); 
		*/

		$db = DB::getConnection();

		$newsList = array();

		$result = $db->query('SELECT * FROM posts'); 

		$i = 0; 

		while($row = $result->fetch()){
			$newsList[$i]['id'] = $row['id'];
			$newsList[$i]['title'] = $row['title'];
		$i++; 
		}

		return $newsList; 

	}

	public static function getElementById($id){
		//Запрос к БД

		$id = intval($id);
		if($id){
			/*$host = 'localhost'; 
			$dbname = 'php-practice'; 
			$user = 'root'; 
			$password = ''; 

			$db = new PDO("mysql:host=$host;dbname=$dbname", $user, $password); 
			*/

			$db = DB::getConnection(); 

			$result = $db->query('SELECT * FROM posts WHERE id='.$id);
			//Настройка вывода
			$result->setFetchMode(PDO::FETCH_ASSOC);

			$row = $result->fetch();

			return $row;  
		}
	}
}
```
```/components/DB.php```
```php
<?php 

class DB
{
	public static function getConnection(){

		$paramsPath = ROOT.'/config/db_params.php';

		$params = include_once($paramsPath);

		$dsn = "mysql:host={$params['host']};dbname={$params['dbname']}"; 

		$db = new PDO($dsn, $params['user'], $params['password']);

		return $db; 
	}
}
```
```/config/db_params.php```
```php
<?php 

return [
	'host' => 'localhost', 
	'dbname'=> 'php-practice', 
	'user' => 'root',
	'password' => '' 
]; 
```
```/views/news/index.php```
```php
<?php foreach($newsItems as $newsItem): ?>
	<p><?=$newsItem['title']; ?></p>
	<a href = "/news/sport/<?=$newsItem['id'];?>">Подробнее</a>
<?php endforeach; ?>
```