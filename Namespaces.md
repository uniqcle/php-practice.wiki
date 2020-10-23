<details> 
<summary> Код без Namespace  </summary> 

Но в этом случае можем столкнуться, когда подключим библиотеку, у кот. уже есть класс Point

```php
############КОД БИБЛИОТЕКИ######################

interface Point {
    public function getPointCoordinates();
}

class Canvas {
    public function paint(Point $point) {
        list($x, $y, $z) = $point->getPointCoordinates();
        echo "[x = $x; y = $y; z = $z]\n";
    }
}

##########РЕАЛИЗАЦИЯ ИНТЕРФЕЙСА########################

class DecartPoint implements Point
{
    public $x;
    public $y;
    public $z;

    public function __construct($x, $y, $z)
    {
        $this->x = $x;
        $this->y = $y;
        $this->z = $z;
    }

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}

#########КОД ПРОГРАММЫ#########################

$canvas = new Canvas();
$point = new DecartPoint(5, 3, 7);

$canvas->paint($point);

echo get_class($canvas) . PHP_EOL;
echo get_class($point) . PHP_EOL;
```

</details>

<details> 
<summary> Простой вариант Namespace  </summary> 

```{}``` если хотим поместить в одном файле несколько калассов. 

```php
namespace graphics
{
    interface Point {
        public function getPointCoordinates();
    }

    class Canvas {
        public function paint(Point $point) {
            list($x, $y, $z) = $point->getPointCoordinates();
            echo "[x = $x; y = $y; z = $z]\n";
        }
    }
}

namespace points
{
    class Point implements \graphics\Point
    {
        public $x;
        public $y;
        public $z;

        public function __construct($x, $y, $z)
        {
            $this->x = $x;
            $this->y = $y;
            $this->z = $z;
        }

        public function getPointCoordinates() {
            return [$this->x, $this->y, $this->z];
        }
    }
}

namespace
{
    $canvas = new \graphics\Canvas();
    $point = new \points\Point(5, 3, 7);

    $canvas->paint($point);

    echo get_class($canvas) . PHP_EOL;
    echo get_class($point) . PHP_EOL;
}
```

</details>

<details> 
<summary> Использование директивы use. Классы в одном файле </summary> 

В ```use``` ```\``` можно не использовать. Он сам понимает что с начала идем. 

```php
namespace demo03\graphics
{
    interface Point {
        public function getPointCoordinates();
    }

    class Canvas {
        public function paint(Point $point) {
            list($x, $y, $z) = $point->getPointCoordinates();
            echo "[x = $x; y = $y; z = $z]\n";
        }
    }
}

namespace demo03\points
{
    use demo03\graphics\Point as BasePoint;

    class Point implements BasePoint
    {
        public $x;
        public $y;
        public $z;

        public function __construct($x, $y, $z)
        {
            $this->x = $x;
            $this->y = $y;
            $this->z = $z;
        }

        public function getPointCoordinates() {
            return [$this->x, $this->y, $this->z];
        }
    }
}

namespace
{
    use demo03\graphics\Canvas;
    use demo03\points\Point;
    use demo\points\Point as SubPoint; 

    $canvas = new Canvas();
    $point = new Point(5, 3, 7);
    $subPoint = new SubPoint(5, 2, 8); 

    $canvas->paint($point);

    echo get_class($canvas) . PHP_EOL;
    echo get_class($point) . PHP_EOL;
}
```

</details>

<details> 
<summary> В use можно переименовывать классы через директиву as </summary> 

```php
namespace demo03\graphics
{
    interface Point {
        public function getPointCoordinates();
    }

    class Canvas {
        public function paint(Point $point) {
            list($x, $y, $z) = $point->getPointCoordinates();
            echo "[x = $x; y = $y; z = $z]\n";
        }
    }
}

namespace demo03\points
{
    use demo03\graphics\Point as BasePoint;

    class Point implements BasePoint
    {
        public $x;
        public $y;
        public $z;

        public function __construct($x, $y, $z)
        {
            $this->x = $x;
            $this->y = $y;
            $this->z = $z;
        }

        public function getPointCoordinates() {
            return [$this->x, $this->y, $this->z];
        }
    }
}

namespace
{
    use demo03\graphics\Canvas;
    use demo03\points\Point;

    $canvas = new Canvas();
    $point = new Point(5, 3, 7);

    $canvas->paint($point);

    echo get_class($canvas) . PHP_EOL;
    echo get_class($point) . PHP_EOL;
}
```

</details>

<details> 
<summary> Разносим по разным папкам реализацию, классы, интерфейсы </summary> 

```
index.php
         /graphics/
                  Canvas.php
                  Point.php
        /  points /Point.php
```

```index.php```

```php
// КОД ПРОГРАММЫ 
use demo04\graphics\Canvas;
use demo04\points\Point;

$canvas = new Canvas();
$point = new Point(5, 3, 7);

$canvas->paint($point);

echo get_class($canvas) . PHP_EOL;
echo get_class($point) . PHP_EOL;
 
```


```graphics/Canvas.php```
```php
// КОД БИБЛИОТЕКИ 
namespace demo04\graphics;

class Canvas {
    public function paint(Point $point) {
        list($x, $y, $z) = $point->getPointCoordinates();
        echo "[x = $x; y = $y; z = $z]\n";
    }
}
```

```graphics/Point.php```
```php
namespace demo04\graphics;

interface Point {
    public function getPointCoordinates();
}
```

```points/Point.php```

```php
// РЕАЛИЗАЦИЯ ИНТЕРФЕЙСА 
namespace demo04\points;

use demo04\graphics\Point as BasePoint;

class Point implements BasePoint
// class Point implements \demo04\graphics\Point
{
    public $x;
    public $y;
    public $z;

    public function __construct($x, $y, $z)
    {
        $this->x = $x;
        $this->y = $y;
        $this->z = $z;
    }

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}
```

</details>


<details> 
<summary> Также необходимо include файлов  </summary> 

```index.php```
```php
use demo05\graphics\Canvas;
use demo05\points\Point;

include_once __DIR__ . '/graphics/Point.php';
include_once __DIR__ . '/graphics/Canvas.php';
include_once __DIR__ . '/points/Point.php';

$canvas = new Canvas();
$point = new Point(5, 3, 7);

$canvas->paint($point);

echo get_class($canvas) . PHP_EOL;
echo get_class($point) . PHP_EOL;
```

```graphics/Canvas.php```
```php
namespace demo05\graphics;

class Canvas {
    public function paint(Point $point) {
        list($x, $y, $z) = $point->getPointCoordinates();
        echo "[x = $x; y = $y; z = $z]\n";
    }
}
```

```graphics/Point.php```
```php
namespace demo05\graphics;

interface Point {
    public function getPointCoordinates();
}
```

```points/Point.php```
```php
namespace demo05\points;

use demo05\graphics\Point as BasePoint;

class Point implements BasePoint
{
    public $x;
    public $y;
    public $z;

    public function __construct($x, $y, $z)
    {
        $this->x = $x;
        $this->y = $y;
        $this->z = $z;
    }

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}
```

</details>

<details> 
<summary> Внедряем ф-ию автозагрузчик spl_autoload_register </summary> 

Регистрирует ф-ию автозагрузки. Если встречает класс, выводит его название. 

```php
use demo05\graphics\Canvas;
use demo05\points\Point;

function autoload($class){
  echo $class.'<br>'; 
  exit; 
}

spl_autoload_register( 'autoload' ); 

//$canvas = new Canvas();
$point = new Point(5, 3, 7);

$canvas->paint($point).'</br>';

echo get_class($canvas) . '</br>';
echo get_class($point) . '</br>';
```

</details>

<details> 
<summary> Автозагрузка классов spl_autoload_register </summary> 

```php
use graphics\Canvas;
use points\Point;
 
function autoload($class){
  require_once  dirname(__DIR__) . '/html/' . str_replace('\\', '/', $class) . '.php';
}

spl_autoload_register( 'autoload' ); 
 
  
$canvas = new Canvas();
$point = new Point(5, 3, 7);

$canvas->paint($point).'</br>';

echo get_class($canvas) . '</br>';
echo get_class($point) . '</br>';
```

</details>

<details> 
<summary> Автозагрузчик, кот. предоставляет composer  </summary> 

Все классы с пространством имен начинающиеся с ```"demo08\``` грузить из корневой папки. 

```
index.php
composer.json
vendor
  - autoload.php
  - composer
graphics
  - Canvas.php
  - Point.php
points
  - Point.php
```

```index.php```
```php
use demo08\graphics\Canvas;
use demo08\points\Point;

require_once __DIR__ . '/vendor/autoload.php';

$canvas = new Canvas();
$point = new Point(5, 3, 7);

$canvas->paint($point);

echo get_class($canvas) . PHP_EOL;
echo get_class($point) . PHP_EOL;
```

```composer.json```

```php
{
    "autoload": {
        "psr-4": {
            "demo08\\": ""
        }
    }
}
```

```graphics/Canvas.php```
```php
namespace demo08\graphics;

class Canvas {
    public function paint(Point $point) {
        list($x, $y, $z) = $point->getPointCoordinates();
        echo "[x = $x; y = $y; z = $z]\n";
    }
}
```

```graphics/Point.php```
```php
namespace demo08\graphics;

interface Point {
    public function getPointCoordinates();
}
```

```points/Point.php```
```php
namespace demo08\points;

use demo08\graphics\Point as BasePoint;

class Point implements BasePoint
{
    public $x;
    public $y;
    public $z;

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }

    public function __construct($x, $y, $z)
    {
        $this->x = $x;
        $this->y = $y;
        $this->z = $z;
    }
}
```


</details>

