A estrutura de eventos do minerva-collections utiliza a biblioteca [zend-eventmanager](https://framework.zend.com/manual/2.3/en/modules/zend.event-manager.event-manager.html). Sendo assim, não há nada de novo para aprender além do nome dos eventos implementados nas coleções. Os eventos são os mesmos tanto para objetos Collection como para objetos Dictionary.

```php
$callback = function(Zend\EventManager\Event $e){
   echo "Um carro está sendo adicionado...";
}

$garage = new Collection();
$garage->getEventManager()->attach('beforeAdd', $callback);
$garage->add('BMW M3 1995'); // Um carro está sendo adicionado...

$garage = new Dictionary();
$garage[0] = 'Mercedez AMG';  // Um carro está sendo adicionado...
```

|Evento|Descrição|Parâmetros|
|------|---------|----------|
|beforeAdd|Disparado antes de um item ser adicionado| $item |
|afterAdd|Disparado após um item ser adicionado | $item |
|beforeClear|Disparado antes da coleção ser limpa | |
|afterClear|Disparado após a coleção ser limpa | |