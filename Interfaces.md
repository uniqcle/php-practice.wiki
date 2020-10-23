## class Measurer

<details> 
<summary> class Measurer, Table Измеряем размеры стола </summary> 

```php
class Measurer
{
    public function maxSize($obj) {
        return max($obj->getWidth(), $obj->getHeight());
    }
}

class Table
{
    public function getWidth() { return 95; }
    public function getHeight() { return 12; }
}

$measurer = new Measurer();

$table = new Table();

echo $measurer->maxSize($table) . PHP_EOL;
```

</details>

<details> 
<summary> Добавляем другие объекты, кот. можно измерить </summary> 

```php
class Measurer
{
    public function maxSize($obj) {
        return max($obj->getWidth(), $obj->getHeight());
    }
}

class Table
{
    public function getWidth() { return 95; }
    public function getHeight() { return 12; }
    public function getColor() { return 0xFF0000; }
    public function getMaterial() { return 'wood'; }
}

class Kettle
{
    public function move($x, $y) {  }
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
    public function getColor() { return 0xFF0000; }
}

class Border
{
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
}

class Lamp
{
    public function move($x, $y) {  }
    public function getColor() { return 0x00A900; }
}

$measurer = new Measurer();

$table = new Table();
$kettle = new Kettle();

echo $measurer->maxSize($table) . PHP_EOL;
echo $measurer->maxSize($kettle) . PHP_EOL;
```

</details>

<details> 
<summary> Для контроля типа создаем абстракт. класс и наследуемся от него </summary> 

```php
abstract class Measurable
{
    abstract public function getWidth();
    abstract public function getHeight();
}

class Measurer
{
    public function maxSize(Measurable $obj) {
        return max($obj->getWidth(), $obj->getHeight());
    }
}

class Table extends Measurable
{
    public function getWidth() { return 95; }
    public function getHeight() { return 12; }
    public function getPoligons() { return []; }
    public function getColor() { return 0xFF0000; }
}

class Kettle extends Measurable
{
    public function move($x, $y) {  }
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
    public function getPoligons() { return []; }
    public function getColor() { return 0xFF0000; }
}

class Border
{
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
}

class Lamp
{
    public function move($x, $y) {  }
    public function getPoligons() { return []; }
    public function getColor() { return 0x00A900; }
}

$measurer = new Measurer();

$table = new Table();
$kettle = new Kettle();

echo $measurer->maxSize($table) . PHP_EOL;
echo $measurer->maxSize($kettle) . PHP_EOL;
```

</details>

<details> 
<summary> Но абстракт. класс не удобен, поскольку не поддерживает множеств. наследования </summary> 

```php
interface Measurable
{
    public function getWidth();
    public function getHeight();
}

class Measurer
{
    public function maxSize(Measurable $obj) {
        return max($obj->getWidth(), $obj->getHeight());
    }
}

class Table implements Measurable
{
    public function getWidth() { return 95; }
    public function getHeight() { return 12; }
    public function getPoligons() { return []; }
    public function getColor() { return 0xFF0000; }
}

class Kettle implements Measurable
{
    public function move($x, $y) {  }
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
    public function getPoligons() { return []; }
    public function getColor() { return 0xFF0000; }
}

class Border implements Measurable
{
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
}

class Lamp
{
    public function move($x, $y) {  }
    public function getPoligons() { return []; }
    public function getColor() { return 0x00A900; }
}

$measurer = new Measurer();

$table = new Table();

echo $measurer->maxSize($table) . PHP_EOL;
```

</details>

<details> 
<summary> Создаем Интерфейсы, в кот. объеденяем методы по типу </summary> 

С переменными Интерфейс не работает, а вот с константами работает. 

```php
interface Measurable {
    const ACTIVE = 1; 

    public function getWidth();
    public function getHeight();
}

interface Movable {
    public function move($x, $y);
}

interface Visible {
    public function getPoligons();
    public function getColor();
}

class Measurer {  // Измеряет объекты
    public function maxSize(Measurable $obj) {
        Measurable::ACTIVE; 
        return max($obj->getWidth(), $obj->getHeight());
    }
}

class Physics {   // Двигает объекты
    public function push(Movable $obj, $x, $y) {
        $obj->move($x, $y);
    }
}

class Renderer {  // Рисует объекты
    public function render(Visible $obj) {
        foreach ($obj->getPoligons() as $poligon) {
            $this->renderPoligon($poligon, $obj->getColor());
        }
    }
    private function renderPoligon($poligon, $color) { }
}

###################################################

class Table implements Measurable, Visible
{
    public function getWidth() { return 95; }
    public function getHeight() { return 12; }
    public function getPoligons() { return []; }
    public function getColor() { return 0xFF0000; }
}

class Kettle implements Measurable, Movable, Visible
{
    public function move($x, $y) {  }
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
    public function getPoligons() { return []; }
    public function getColor() { return 0xFF0000; }
}

class Border implements Measurable
{
    public function getWidth() { return 9; }
    public function getHeight() { return 4; }
}

class Lamp implements Visible, Movable
{
    public function move($x, $y) {  }
    public function getPoligons() { return []; }
    public function getColor() { return 0x00A900; }
}
```

</details>

## class Canvas
<details> 
<summary> Создаем холст и рисуем точку, линию в Декартовой системе координат </summary> 

```php
class Canvas
{
    public function paint($x, $y, $z)
    {
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line($x1, $y1, $z1, $x2, $y2, $z2)
    {
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

$canvas = new Canvas();

$x = 5;
$y = 7;
$z = -2;

echo $canvas->paint($x, $y, $z);
```

</details>


<details> 
<summary> Если скормить методам координаты в другой системе координат (полярная или цилиндрич) работать не будет </summary> 

```php
class Canvas
{
    public function paint($x, $y, $z)
    {
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line($x1, $y1, $z1, $x2, $y2, $z2)
    {
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

############################################

$canvas = new Canvas();

$x = 5;
$y = 7;
$z = -2;

echo $canvas->paint($x, $y, $z);

$f = 1.7;
$r = 15;
$h = 10;

echo $canvas->paint($f, $r, $h);
```

</details>

<details> 
<summary> Для рисования в других системах координат, необходимо реализовать др. методы </summary> 

```php
class Canvas
{
    public function paintDecart($x, $y, $z)
    {
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function lineDecart($x1, $y1, $z1, $x2, $y2, $z2)
    {
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }

    public function paintCilindrical($f, $r, $h)
    {
        return $this->paintDecart($r * cos($f), $r * sin($f), $h);
    }

    public function lineCilindrical($f1, $r1, $h1, $f2, $r2, $h2)
    {
        return $this->lineDecart($r1 * cos($f1), $r1 * sin($f1), $h1, $r2 * cos($f2), $r2 * sin($f2), $h2);
    }

    public function lineDecartToCilindrical($x, $y, $z, $f, $r, $h)
    {
        return $this->lineDecart($x, $y, $z, $r * cos($f), $r * sin($f), $h);
    }

    public function lineCilindricalToDecart($f, $r, $h, $x, $y, $z)
    {
        return $this->lineDecart($r * cos($f), $r * sin($f), $h, $x, $y, $z);
    }
}

############################################

$canvas = new Canvas();

$x = 5;
$y = 7;
$z = -2;

echo $canvas->paintDecart($x, $y, $z);

$f = 1.7;
$r = 15;
$h = 10;

echo $canvas->paintCilindrical($f, $r, $h);
```

</details>

<details> 
<summary> Для наглядности оставим отрисовку только неск. методов из разных систем координат </summary> 

```php
class Canvas
{
    public function paintDecart($x, $y, $z)
    {
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function paintCilindrical($f, $r, $h)
    {
        return $this->paintDecart($r * cos($f), $r * sin($f), $h);
    }

    public function paintSpherical($r, $f, $t)
    {
        return $this->paintDecart($r * cos($f) * sin($t), $r * sin($f) * cos($t), $r * cos($t));
    }

    // ...
}

############################################

$canvas = new Canvas();

$x = 5;
$y = 7;
$z = -2;

echo $canvas->paintDecart($x, $y, $z);

$f = 1.7;
$r = 5;
$h = 8;

echo $canvas->paintCilindrical($f, $r, $h);

$r = 8;
$f = 1.7;
$t = 2.5;

echo $canvas->paintSpherical($r, $f, $t);
```

</details>

<details> 
<summary> Создаем класс Точка с координатами в качестве аттрибутов. Декартова система </summary> 

```php
class Canvas
{
    public function paint(Point $point)
    {
        $x = $point->x;
        $y = $point->y;
        $z = $point->z;

        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line(Point $from, Point $to)
    {
        $x1 = $from->x;
        $y1 = $from->y;
        $z1 = $from->z;

        $x2 = $to->x;
        $y2 = $to->y;
        $z2 = $to->z;

        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

class Point
{
    public $x;
    public $y;
    public $z;
}

############################################

$canvas = new Canvas();

$point = new Point();

$point->x = 5;
$point->y = 7;
$point->z = -2;

echo $canvas->paint($point);
```

</details>


<details> 
<summary> Если необходимо точки из разных систем координат. Но работать будет только с декартовой системой </summary> 

```php
class Canvas
{
    public function paint(Point $point)
    {
        $x = $point->x;
        $y = $point->y;
        $z = $point->z;

        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line(Point $from, Point $to)
    {
        $x1 = $from->x;
        $y1 = $from->y;
        $z1 = $from->z;

        $x2 = $to->x;
        $y2 = $to->y;
        $z2 = $to->z;

        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

abstract class Point
{
}

class DecartPoint extends Point
{
    public $x;
    public $y;
    public $z;
}

class CilindricalPoint extends Point
{
    public $f;
    public $r;
    public $h;
}

class SphericalPoint extends Point
{
    public $r;
    public $f;
    public $t;
}

############################################

$canvas = new Canvas();

$point = new DecartPoint();

$point->x = 5;
$point->y = 7;
$point->z = -2;

echo $canvas->paint($point);

$point = new CilindricalPoint();

$point->f = 5;
$point->r = 7;
$point->h = -2;

echo $canvas->paint($point);

$point = new SphericalPoint();

$point->r = 5;
$point->f = 7;
$point->t = -2;

echo $canvas->paint($point);
```

</details>


<details> 
<summary> Передаем абстракт. Точку, а потом проверяем какого типа на самом деле эта точка </summary> 

```php
use Exception;

class Canvas
{
    public function paint(Point $point)
    {
        if ($point instanceof DecartPoint) {
            $x = $point->x;
            $y = $point->y;
            $z = $point->z;
        } elseif ($point instanceof CilindricalPoint) {
            $x = $point->r * cos($point->f);
            $y = $point->r * sin($point->f);
            $z = $point->h;
        } elseif ($point instanceof SphericalPoint) {
            $x = $point->r * cos($point->f) * sin($point->t);
            $y = $point->r * sin($point->f) * cos($point->t);
            $z = $point->r * cos($point->t);
        } else {
            throw new Exception('Unsupported coordinat system');
        }
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line(Point $from, Point $to)
    {
        if ($from instanceof DecartPoint) {
            $x1 = $from->x;
            $y1 = $from->y;
            $z1 = $from->z;
        } elseif ($from instanceof CilindricalPoint) {
            $x1 = $from->r * cos($from->f);
            $y1 = $from->r * sin($from->f);
            $z1 = $from->h;
        } elseif ($from instanceof SphericalPoint) {
            $x1 = $from->r * cos($from->f) * sin($from->t);
            $y1 = $from->r * sin($from->f) * cos($from->t);
            $z1 = $from->r * cos($from->t);
        } else {
            throw new Exception('Unsupported coordinat system');
        }
        if ($to instanceof DecartPoint) {
            $x2 = $to->x;
            $y2 = $to->y;
            $z2 = $to->z;
        } elseif ($to instanceof CilindricalPoint) {
            $x2 = $to->r * cos($to->f);
            $y2 = $to->r * sin($to->f);
            $z2 = $to->h;
        } elseif ($to instanceof SphericalPoint) {
            $x2 = $to->r * cos($to->f) * sin($to->t);
            $y2 = $to->r * sin($to->f) * cos($to->t);
            $z2 = $to->r * cos($to->t);
        } else {
            throw new Exception('Unsupported coordinat system');
        }
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

abstract class Point
{
}

class DecartPoint extends Point
{
    public $x;
    public $y;
    public $z;
}

class CilindricalPoint extends Point
{
    public $f;
    public $r;
    public $h;
}

class SphericalPoint extends Point
{
    public $r;
    public $f;
    public $t;
}

############################################

$canvas = new Canvas();

$point = new DecartPoint();

$point->x = 5;
$point->y = 7;
$point->z = -2;

echo $canvas->paint($point);

$point = new CilindricalPoint();

$point->f = 5;
$point->r = 7;
$point->h = -2;

echo $canvas->paint($point);

$point = new SphericalPoint();

$point->r = 5;
$point->f = 7;
$point->t = -2;

echo $canvas->paint($point);
```

</details>

<details> 
<summary> Добавляем методы расчета точки к дочерним классам Point </summary> 

```php
class Canvas
{
    public function paint(Point $point)
    {
        if ($point instanceof DecartPoint) {
            $x = $point->x;
            $y = $point->y;
            $z = $point->z;
        } elseif ($point instanceof CilindricalPoint) {
            $x = $point->r * cos($point->f);
            $y = $point->r * sin($point->f);
            $z = $point->h;
        } elseif ($point instanceof SphericalPoint) {
            $x = $point->r * cos($point->f) * sin($point->t);
            $y = $point->r * sin($point->f) * cos($point->t);
            $z = $point->r * cos($point->t);
        } else {
            throw new Exception('Unsupported coordinat system');
        }
        return "[x = $x; y = $y; z = $z]\n";
    }

    // ...
}

abstract class Point
{
    abstract public function getPointCoordinates();
}

class DecartPoint extends Point
{
    public $x;
    public $y;
    public $z;

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}

class CilindricalPoint extends Point
{
    public $f;
    public $r;
    public $h;

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f),
            $this->r * sin($this->f),
            $this->h
        ];
    }
}

class SphericalPoint extends Point
{
    public $r;
    public $f;
    public $t;

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f) * sin($this->t),
            $this->r * sin($this->f) * cos($this->t),
            $this->r * cos($this->t)
        ];
    }
}

############################################

$canvas = new Canvas();

$point = new DecartPoint();

$point->x = 5;
$point->y = 7;
$point->z = -2;

echo $canvas->paint($point);

$point = new CilindricalPoint();

$point->f = 5;
$point->r = 7;
$point->h = -2;

echo $canvas->paint($point);

$point = new SphericalPoint();

$point->r = 5;
$point->f = 7;
$point->t = -2;

echo $canvas->paint($point);
```

</details>

<details> 
<summary> Дорабатываем методы класса Canvas и дочерних Point </summary> 

```php

class Canvas
{
    public function paint(Point $point)
    {
        list($x, $y, $z) = $point->getPointCoordinates();
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line(Point $from, Point $to)
    {
        list($x1, $y1, $z1) = $from->getPointCoordinates();
        list($x2, $y2, $z2) = $to->getPointCoordinates();
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

abstract class Point
{
    abstract public function getPointCoordinates();
}

############################################

class DecartPoint extends Point
{
    public $x;
    public $y;
    public $z;

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}

class CilindricalPoint extends Point
{
    public $f;
    public $r;
    public $h;

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f),
            $this->r * sin($this->f),
            $this->h
        ];
    }
}

class SphericalPoint extends Point
{
    public $r;
    public $f;
    public $t;

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f) * sin($this->t),
            $this->r * sin($this->f) * cos($this->t),
            $this->r * cos($this->t)
        ];
    }
}

############################################

$canvas = new Canvas();

$point = new DecartPoint();

$point->x = 5;
$point->y = 7;
$point->z = -2;

echo $canvas->paint($point);

$point = new CilindricalPoint();

$point->f = 5;
$point->r = 7;
$point->h = -2;

echo $canvas->paint($point);

$point = new SphericalPoint();

$point->r = 5;
$point->f = 7;
$point->t = -2;

echo $canvas->paint($point);
```

</details>

<details> 
<summary> Избавляемся от абстракт. класса Point.  Нам необходимо множеств. наследование </summary> 

Поскольку абстракт. класс может уже где-то существовать. Добавляем Интерфейс.

```php
interface Point
{
    public function getPointCoordinates();
}

class Canvas
{
    public function paint(Point $point)
    {
        list($x, $y, $z) = $point->getPointCoordinates();
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line(Point $from, Point $to)
    {
        list($x1, $y1, $z1) = $from->getPointCoordinates();
        list($x2, $y2, $z2) = $to->getPointCoordinates();
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

############################################

class DecartPoint implements Point
{
    public $x;
    public $y;
    public $z;

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}

class CilindricalPoint implements Point
{
    public $f;
    public $r;
    public $h;

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f),
            $this->r * sin($this->f),
            $this->h
        ];
    }
}

class SphericalPoint implements Point
{
    public $r;
    public $f;
    public $t;

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f) * sin($this->t),
            $this->r * sin($this->f) * cos($this->t),
            $this->r * cos($this->t)
        ];
    }
}

class NullPoint implements Point
{
    public function getPointCoordinates() {
        return [0, 0, 0];
    }
}

############################################

$canvas = new Canvas();

$point = new DecartPoint();

$point->x = 5;
$point->y = 7;
$point->z = -2;

echo $canvas->paint($point);

$point = new CilindricalPoint();

$point->f = 5;
$point->r = 7;
$point->h = -2;

echo $canvas->paint($point);

$point = new SphericalPoint();

$point->r = 5;
$point->f = 7;
$point->t = -2;

echo $canvas->paint($point);

$point = new NullPoint();

echo $canvas->paint($point);
```

</details>

<details> 
<summary> Добавляем дополнительную поддержку системы координат </summary> 

```php
interface Point
{
    public function getPointCoordinates();
}

class Canvas
{
    public function paint(Point $point)
    {
        list($x, $y, $z) = $point->getPointCoordinates();
        return "[x = $x; y = $y; z = $z]\n";
    }

    public function line(Point $from, Point $to)
    {
        list($x1, $y1, $z1) = $from->getPointCoordinates();
        list($x2, $y2, $z2) = $to->getPointCoordinates();
        return "[x = $x1; y = $y1; z = $z1] - [x = $x2; y = $y2; z = $z2]\n";
    }
}

############################################

class DecartPoint implements Point
{
    private $x;
    private $y;
    private $z;

    public function __construct($x, $y, $z) {
        $this->x = $x;
        $this->y = $y;
        $this->x = $x;
    }

    public function getPointCoordinates() {
        return [$this->x, $this->y, $this->z];
    }
}

class CilindricalPoint implements Point
{
    private $f;
    private $r;
    private $h;

    public function __construct($f, $r, $h) {
        $this->f = $f;
        $this->r = $r;
        $this->h = $h;
    }

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f),
            $this->r * sin($this->f),
            $this->h
        ];
    }
}

class SphericalPoint implements Point
{
    private $r;
    private $f;
    private $t;

    public function __construct($r, $f, $t) {
        $this->r = $r;
        $this->f = $f;
        $this->t = $t;
    }

    public function getPointCoordinates() {
        return [
            $this->r * cos($this->f) * sin($this->t),
            $this->r * sin($this->f) * cos($this->t),
            $this->r * cos($this->t)
        ];
    }
}

############################################

$canvas = new Canvas();

echo $canvas->paint(new DecartPoint(5, 7, -2));
echo $canvas->paint(new CilindricalPoint(8, 6, 1));
echo $canvas->paint(new SphericalPoint(4, -2, 8));

echo $canvas->line(new SphericalPoint(4, 1.3, 8), new CilindricalPoint(8, 6, 1));
```

</details>