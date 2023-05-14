# spl_autoload_registerについて
# 前提知識
phpの場合、実行したphpファイルの中で、定義していないクラスを使用する（newする）とエラーになる

```php
<?php

$sampleClass = new SampleClass()

// 以下のエラーが送出される
=> PHP Fatal error:  Uncaught Error: Class 'SampleClass' not found in hogehoge.php:行数
```

この状況を回避するには、未定義のクラスを使用する前に、requireしておく必要がある

```php
<?php

require {対象クラスファイルのパス}

$sampleClass = new SampleClass()

// エラーは出ない
```

しかし、この場合、使用するクラスファイルについては、全てrequireしなければならず、多くのファイルを必要とする場合に、肥大化する

こちらを回避するために、今回説明するspl_autoload_registerを使用する

具体的には、未定義、もしくはrequireされていないクラスが使用された場合に、この関数が最終的に実行され、クラスが登録されていればそのクラスがnewされる
といった仕組みを構築することができる

# 本題

## spl_autoload_registerの簡単な使用方法

### ディレクトリ構成
```
src
|---- classDir
|   |---- SampleA.php
|   |---- SampleB.php
|
---- test.php
```

### test.php
```php
<?php

spl_autoload_register(function ($class_name) {
    include __DIR__ . '/classDir/'. $class_name . '.php';
});

$sampleA = new SampleA();
$sampleB = new SampleB();
```
## 解説
- test.phpにてSampleA, SampleBは未定義かつ、requireされていないため、通常であればエラーとなるが
最終的に、spl_autoload_registerにてincludeが行われるため、読み込むことができる
- いわば最終的な救済を行うような立ち回りをするメソッドであると言える

## spl_autoload_registerの汎用的な使用方法

### ディレクトリ構成

```
src
|---- classDir
|   |---- SampleA.php
|   |---- SampleB.php
|
---- test.php
```

### test.php
```php
<?php

class ClassLoader
{
    protected $dirs;

    public function registerDir(string $dir)
    {
        $this->dirs[] = $dir
    }

    public function register()
    {
        spl_autoload_register(array($this, 'loadClass'));
    }

    public function loadClass($class)
    {
        foreach($this->dirs, as $dir)
        {
            $filePath = $dir . '/' . $class . '.php';

            if (is_readable($filePath))
            {
                require $file;
                return;
            }
        }
    }
}

$loader = new ClassLoader();

$loader->registerDir(dirname(__FILE__) . '/classDir');
$loader->register();

$sampleA = new SampleA();
$sampleB = new SampleB();
```
## 解説
- まず、registerDirで読み込みたいクラスが格納されているディレクトリを登録する
- その後、registerメソッドによって、実際にspl_autoload_registerを実行している。
spl_autoload_registerメソッドの引数はcallableのため、実行されている実態は、loadClassメソッドである。
- loadClassメソッドでは、未定義、requireされていないクラスがnewされた時のclass名が引数にわたってくるため、registerDirで登録したディレクトリを全検索し、対象のクラスが存在すれば、そのクラスをrequireする

# 備考
## コールバック/Callableについて
[PHPドキュメント](https://www.php.net/manual/ja/language.types.callable.php)
```php
<?php 

// コールバック関数の例
function my_callback_function() {
    echo 'hello world!';
}

// コールバックメソッドの例
class MyClass {
    static function myCallbackMethod() {
        echo 'Hello World!';
    }
}

// タイプ 1: 単純なコールバック
call_user_func('my_callback_function'); 

// タイプ 2: staticメソッドのコール
call_user_func(array('MyClass', 'myCallbackMethod')); 

// タイプ 3: オブジェクトメソッドのコール
$obj = new MyClass();
call_user_func(array($obj, 'myCallbackMethod'));
```