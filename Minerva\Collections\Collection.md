Uma coleção é um conjunto de dados armazenados onde não são identificados por uma chave e sim apenas por sua ordem dentro da array. O modelo de armazenamento é igual o de uma pilha, entretanto sua acessibilidade é a mesma de uma array. Todo tipo de coleção de dados implementa [ArrayAccess](http://php.net/manual/pt_BR/class.arrayaccess.php) e [Iterator](http://php.net/manual/pt_BR/class.iterator.php).

## Métodos

### void add(mixed $item)

Os dados de uma coleção podem ser inseridos normalmente utilizando o método _**add($item)**_ e o acesso aos dados pode ser feito através do método _**offsetGet($offset)**_, _**each(callable $callback)**_ ou então utilizando a estrutura normal de array uma vez que as coleções implementam a interface [ArrayAccess](http://php.net/manual/pt_BR/class.arrayaccess.php).

```php
$collection = new Collection();
$collection->add('Audi A3 8L 1.6');
$collection->add('Audi A3 8L 1.8');
$collection->add('Audi A3 8L 1.8T');

echo $collection->offsetGet(0);
// Audi A3 8L 1.6

echo $collection[1];
// Audi A3 8L 1.8

$collection->each(function($item, $key){
   echo $key . ' => ' . $item
});
// 0 => Audi A3 8L 1.6
// 1 => Audi A3 8L 1.8
// 2 => Audi A3 8L 1.8T

foreach($collection as $key => $item){
   echo $key . ' => ' . $item
}
// 0 => Audi A3 8L 1.6
// 1 => Audi A3 8L 1.8
// 2 => Audi A3 8L 1.8T
```

### void each(callable $callback)
O método each foi desenvolvido para solucionar o problema de sugestão que existe nas IDEs por conta do tipo flexível de tipagem do PHP. Definindo o tipo do parâmetro do _callback_ a IDE realiza as sugestões dos métodos normalmente.

```php
$collection->map(function(Carro $carro){
    // Quando for digitar aqui as propriedades de carro
    // serão sugeridas normalmente pela ide.
});
```

Para obter uma tipagem em um foreach, ou for, é necessário realizar uma adaptação da documentação, que por sinal não fica muito elegante nem concreta.
```php
/**
 * @var \DateTime[] $collection
 */
$collection = new Collection();
$collection->add(new \DateTime('1995-05-04'));
$collection->add(new \DateTime('1995-05-05'));
        
foreach ($collection as $data){
   // Aqui o autocomplete funcionará
}
```

### void lock()

O método _**void lock()**_ serve para fechar uma coleção, tornando a mesma acessível somente para leitura e não mais para inserção. A verificação de se a classe está aberta ou fechada pode ser feita pelo método _**bool isReadOnly()**_. Uma vez que a classe é fechada não tem como adicionar novos itens ou remover itens existentes.

```php
$solitaria = new Collection();
$solitaria->add('Luiz Inácio Lula da Silva');
$solitaria->lock();

$solitaria->add('Dilma Vana Rousseff');
// ReadOnlyStorageException

$solitaria->offsetUnset(0);
// ReadOnlyStorageException

$solitaria->clear();
// ReadOnlyStorageException

$solitaria[0] = null;
// ReadOnlyStorageException

$solitaria->isReadOnly();
// true
```

### void setCapacity(int $capacity)
No caso de se precisar de uma coleção de capacidade limitada, mas que não é fechada para escrita, pode usar o método setCapacity.

```php
$garagem = new Collection();
$garagem->setCapacity(2);
$garagem->add(new Carro('Audi A3 1.8T 2006');
$garagem->add(new Carro('BMW M3 1995'));

$garagem->add(new Carro('Fiat Marea Turbo'));
// MaxCapacityReachedException
// (não vamos explodir a garagem, certo?)

$garagem->setCapacity(1);
// InvalidCapacityException 

$garagem->offsetUnset(1); // Remove a BMW
$garagem->setCapacity(1);
// Agora sim

$garagem->add(new Carro('BMW M3 1995'));
// MaxCapacityReachedException
```

### Collection filter(callable $callback)

Com esse método é possível gerar uma nova coleção de dados a partir de um coleção já existente utilizando as propriedades dos itens armazenados como parâmetro. Lembrando que o método filter retorna um clone da coleção filtrada com apenas as propriedades que atendem ao critério de filtragem.

```php

// Adicionando as maçãs em um cesto
$cesto = new Collection();
$cesto->add(['nome' => 'maçã', 'podre' => true]);
$cesto->add(['nome' => 'maçã', 'podre' => true]);
$cesto->add(['nome' => 'maçã', 'podre' => false]);
$cesto->add(['nome' => 'maçã', 'podre' => false]);

$cestoBom = $cesto->filter(function($fruta){
   return $fruta['podre'] === false;
});

$cestoBom->each(function($fruta, $key){
   echo "A fruta {$fruta['nome']} {$key} está podre? {$fruta['podre']}";
});

// A fruta maçã 2 está podre? false
// A fruta maçã 3 está podre? false

```

### void copyTo($array, $override = true)

Esse método serve para exportar elementos de uma coleção para uma array ou para outra coleção.

```php
$array = [3, 2, 1, 4, 5, 6];

$collection = new Collection();
$collection->add(1);
$collection->add(2);
$collection->add(3);
$collection->add(4);
$collection->add(5);
$collection->add(6);
$collection->add(7);

$collection->copyTo($array);

echo $collection[0]; // 1
echo $collection[1]; // 2
echo $collection[2]; // 3
```

Quando setamos o parâmetro _**$override = false**_ se já na array de destino já houver uma chave com o mesmo nome ela não será sobrescrita como quando o parâmetro _**$override = true**_.

```php
$array = [9];

$collection = new Collection();
$collection->add(1);
$collection->add(2);
$collection->add(3);
$collection->copyTo($array, false);

// $array = [9, 2, 3]

```

### int count()

Conta o número de elementos existentes numa coleção

```php
$paises = new Collection();
$paises->add('Alemanha');
$paises->add('Itália');
$paises->add('Japão');

echo $paises->count();
// 3
```

## Eventos

A estrutura de eventos do minerva-collections utiliza a biblioteca [zend-eventmanager](https://framework.zend.com/manual/2.3/en/modules/zend.event-manager.event-manager.html). Sendo assim, não há nada de novo para aprender além do nome dos eventos implementados nas coleções.

```php
$callback = function(Zend\EventManager\Event $e){
   echo "Um carro está sendo adicionado...";
}

$garage = new Collection();
$garage->getEventManager()->attach('beforeAdd', $callback);
$garage->add('BMW M3 1995'); // Um carro está sendo adicionado...
$garage[] = 'Mercedez AMG';  // Um carro está sendo adicionado...
```

|Evento|Descrição|Parâmetros|
|------|---------|----------|
|beforeAdd|Disparado antes de um item ser adicionado| $item |
|afterAdd|Disparado após um item ser adicionado | $item |
|beforeClear|Disparado antes da coleção ser limpa | |
|afterClear|Disparado após a coleção ser limpa | |