## общие сведения.

```
public class ViewSubscriber<V extends BaseView, T> extends rx.Subscriber<T> 
```

где 

<V> - тип View (в терминах `MVP`) с которым можно работать в методах `ViewSubscriber`.

<T> - это тип параметра, который будет приходить в `onNext`.

### Почему стоит использовать `ViewSubscriber`

Данный `Subscriber` в случает возникновения ошибки делегирует ее:

```
view.handleError(e); 
```

Также, в при включенной настройке `CleanBaseSettings.needSubscribeLogs()` в лог будет выведен StackTrack ошибки, с указанием метода в котором была совершена подписка на данные `ViewSubscriber`:

```
E/ViewSubscriber: Start by:
	com.github.mrvilkaman.presentationlayer.fragments.simplelist.SimpleListPresenter.onViewAttached(SimpleListPresenter.java:33)
	com.github.mrvilkaman.presentationlayer.fragments.core.BaseFragment.onCreateView(BaseFragment.java:59)
java.lang.IllegalArgumentException: SimpleException
at com.github.mrvilkaman.presentationlayer.fragments.simplelist.SimpleListPresenter.onViewAttached(SimpleListPresenter.java:33)
at com.github.mrvilkaman.presentationlayer.fragments.core.BaseFragment.onCreateView(BaseFragment.java:59)
at android.support.v4.app.Fragment.performCreateView(Fragment.java:2184)
                                       
```
В данном случае это была такая ошибка:

```
SimpleListPresenter.java

@Override
public void onViewAttached() {
	super.onViewAttached();
	subscribe(Observable.error(new IllegalArgumentException("SimpleException")),new ViewSubscriber<>());
}
```

Также можно переопределить метод `showError()` для того чтобы все ошибки не передавались во `View`.

Если нужно проигнорировать конкретный тип ошибок, можно воспользоваться методом `skipNextError()`, например так:

```
subscribeUI(Observable.error(new InternetConnectionException()),
	new ViewSubscriber<BaseView, Object>() {

		@Override
		public void onError(Throwable e) {
			if (e instanceof InternetConnectionException) {
				skipNextError();
				view().showCustomInternetConnectionExceptionMessage();
			}
			super.onError(e);
		}
	});
```

`super.onError(e);` следует вызывать всегда, иначе в лог не попадет сообщение об ошибке.


### LoadSubscriber

`LoadSubscriber` дополняет `ViewSubscriber` о предназначен для длительной работы. `LoadSubscriber` автоматически показывает прогресс бар в начале работы, и скрывает его при завершении (как с ошибкой, так и без нее).

Также, если `View` которым типипизован `LoadSubscriber` расширяет тип `BindType` но данные из `onNext` будут переданы в метод `void bind(T item)`
 