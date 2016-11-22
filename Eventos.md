A estrutura de eventos do minerva-collections utiliza a biblioteca [zend-eventmanager](https://framework.zend.com/manual/2.3/en/modules/zend.event-manager.event-manager.html). Sendo assim, não há nada de novo para aprender além do nome dos eventos implementados nas coleções. Os eventos são os mesmos tanto para objetos Collection como para objetos Dictionary e todos aqueles que são gerados a partir do [AbstractStorage](https://github.com/minerva-framework/minerva-collections/blob/master/src/Collections/Basis/Abstractions/AbstractStorage.php).

```php
// Evento chamado antes de adicionar um item
$beforeAdd = function(Zend\EventManager\Event $e){
   echo "Um carro está sendo adicionado...";
}

// Evento chamado depois de adicionar um item
$afterAdd = function(Zend\EventManager\Event $e){
   $carros = $e->getTarget()->count();
   echo "A garagem possui {$carros} carro.";
}

$garage = new Collection();
$garage->getEventManager()->attach('beforeAdd', $beforeAdd);
$garage->getEventManager()->attach('afterAdd',  $afterAdd);
$garage->add('BMW M3 1995');
// Um carro está sendo adicionado... 
// A garagem possui um carro

$garage = new Dictionary();
$garage->getEventManager()->attach('beforeAdd', $beforeAdd);
$garage->getEventManager()->attach('afterAdd',  $afterAdd);
$garage[0] = 'Mercedez AMG';
// Um carro está sendo adicionado... 
// A garagem possui um carro
```

|Evento|Descrição|Parâmetros|
|------|---------|----------|
|beforeAdd|Disparado antes de um item ser adicionado| $item |
|afterAdd|Disparado após um item ser adicionado | $item |
|beforeClear|Disparado antes da coleção ser limpa | |
|afterClear|Disparado após a coleção ser limpa | |