O dicionário agrega todas as funções existentes em uma Collection, exceto o método **add($item)**. Nessa documentação irei me reservar apenas a documentar as especializações da classe [Dictionary](https://github.com/minerva-framework/minerva-collections/wiki/Minerva%5CCollections%5CDictionary).

### void offsetSet($offset, $value)

Diferente da coleção, o dicionário não tem um padrão numerico para definição de suas chaves. Assim qualquer valor dos tipos int, float, bool e string podem ser utilizados. Uma particularidade do dicionário é que ele tem a opção de bloquear overrides, ou seja, se você já definiu que **X** é **Y**, o valor de **X** não poderá ser sobrescrito para **Z**.

```php
$englishDictionary = new Dictionary();
$englishDictionary->offsetSet('Hello', 'Oi');
$englishDictionary->offsetSet('Hello', 'Olá');

$germanDictionary = new Dictionary();
$germanDictionary->setOverrideAllowed(false);
$germanDictionary->offsetSet('Hallo', 'Oi');
$germanDictionary->offsetSet('Hallo', 'Olá'); // OverrideOperationException
```

### void each(callable $callback)

O each funciona igual no [Collection](https://github.com/minerva-framework/minerva-collections/wiki/Minerva%5CCollections%5CCollection), a única diferença é a aceitação de um padrão de chaves flexível que exigiu a reimplementação da interface [Iterator](http://php.net/manual/pt_BR/class.iterator.php) na especialização da classe **Dictionary**.

```php
$dictionary = new Dictionary();
$dictionary->offsetSet('PHP', 'Personal Home Page');
$dictionary->offsetSet('PHP', 'Hypertext Preprocessor');
$dictionary->offsetSet('C++', 'See Plus Plus');

$dictionary->each(function($text, $key){
   echo "{$key} => {$text}";
});

// PHP => Hypertext Preprocessor
// C++ => See Plus Plus
```