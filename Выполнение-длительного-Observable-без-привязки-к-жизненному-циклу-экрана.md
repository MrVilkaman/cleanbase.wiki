Очень часто при разработке приложений возникает ситуация, когда нужно оправить данные на сервер и не обязательно дожидаясь результата перейти на другой экран.
Например:
- Оправить фотографию.
- Поставить лайк;
- Предзагрузить данные

Для таких целей был написал провайдер [GlobalSubscriptionManager](https://github.com/MrVilkaman/cleanbase/blob/master/core/src/main/java/com/github/mrvilkaman/domainlayer/providers/GlobalSubscriptionManager.java) 

На данный момент [0.6.0](https://github.com/MrVilkaman/cleanbase/releases/tag/0.6.0) интерфейс имеет 2 метода:

```
<T> void subscribe(Observable<T> qwer);
```

Позволяет выполнить `Observable` вне зависимости от того, где он был запущен. Умеет передавать ошибки в глобальный `EventBus` в очередь `GlobalBusQuery.GLOBAL_ERRORS`

```
<T> Observable<T> subscribeWithResult(Observable<T> qwer);
``` 

Аналогично первому, но умеет возвращать результат в место подписки. Продолжит выполнять работу, в случае отписки от себя.

Примеры работы можно посмотреть в [тестах](https://github.com/MrVilkaman/cleanbase/blob/master/core/src/test/java/com/github/mrvilkaman/datalayer/providers/GlobalSubscriptionManagerImplTest.java) 
