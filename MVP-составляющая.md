Для построения пользовательского интерфейса Cleanbase использует шаблон проектирования Model-View-Presenter (MVP) 

Рассмотрим базовые классы для построения архитектуры в стиле MVP.

## M-составляющая

Через `Model` данные поставляются в `Presenter` например через `Interactor`.Глобально `Model` это `domain` и `data` слои в CleanArchitecture

## V-составляющая
В cleanbase все `View` должны расширять `BaseView` - базовый интерфейс с некоторыми вспомогательными методами для работы с UI.

В свою очередь `BaseView` расширяет `UIResolver` (о методах которого будет написано отдельно!) для работы с разного рода уведомлениями.

```
void showProgress(); 

void hideProgress();

void handleError(Throwable throwable);
```

Последний метод нужен для централизованной обработки ошибок разного рода. В основном используется расширенными версиями [Subscriber`ов](ViewSubscriber) 

В статье о [BaseFragment]() описана одна из реализация `BaseView` на основе `android.support.v4.app.Fragment`

Также [планируется](https://trello.com/c/8nMhx2CS/90-view-baseview-basefragment) реализация на основе `CustomView` для сложных(переиспользуемых) UI элементов.
  

## P-составляющая
Как и в других реализациях, P управляет Моделью и Представлением. Например, извлекает данные из Модели и форматирует их для отображения в Представлении.

## Инициализация

Минимальный презентер имеет следующий вид:
```
public class SomePresenter extends BasePresenter<SomeView> {
	@Inject
	public SomePresenter() {
	}
}
```
`SomeView` наследник от `BaseView`, типизирует `BasePresenter`

Конструктор с аннотаций `@Inject` обязательное условие. Также через конструктор обычно внедряются классы необходимые для работы, такие как [Interactor\`ы](), [Formatter\`ы]() [Cache\`ы]() и другие.

Для доступа к `View` следует использовать одноименный метод `view()`. который вернет расширенный класс `BaseView`

### Жизненный цикл

```
void onViewAttached()
```
В этот момент `View` готово к использованию. Самое время подписаться на события, запросить некоторые данные и т.д.

```
void onViewDetached()
```
В этот момент следует отписаться от прослушивания событий. В этот моменты `Presenter` отпишется от `Rx` подписок, о них ниже:

### Вспомогательные методы

Для удобной работы были добавлены следующие методы: 

```
void subscribe(Observable<T> observable, Subscriber<T> subscriber)
```


Позволяет подписаться на `observable`, ответ принимает в `subscriber`. В случае если `View` отсоединяется от 'Presenter', то отписывает от `observable`

```
void subscribe(Observable<T> observable)
```

Повторят метод выше, но ответ принимает во [`ViewSubscriber`](ViewSubscriber)

```
void subscribeUI(Observable<T> observable, Subscriber<T> subscriber)
```

Повторяет первые метод, но `subscriber` принимает ответ на `Android UI` потоке  