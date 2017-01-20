Источник [тут](http://pedrorijo.com/blog/play-slick/)

Создание приложения Play с Slick с нуля
Список програмного обеспечения, которое вам нужно иметь на вашем компьютере:
* Scala;
* SBT;
* Activator (не обязательно, но приятно для получения шаблона Play приложения);
* MySQL в качестве базы данных

После установки, убедитесь, что у вас запущен сервер MySQL, и есть база данных с именем playScalaSlickExample (вы можете выбрать другое имя, позже будет описано, как его изменить).

Создание веб-приложения

Теперь пришло время, чтобы начать создавать наше приложение. Самый простой способ сделать это:
> activator new application-name play-scala

указав ваше имя приложения путем замены application-name желаемым именем. 
Если вы решили не устанавливать Activator, вы можете создать проект SBT вручную, добавив зависимости и [правильную структуру папок](https://www.playframework.com/documentation/2.0/Anatomy).

В этот момент вы должны иметь базовый шаблон, что-то вроде [этого](https://github.com/pedrorijo91/play-slick3-steps/tree/step1)
Следующим шагом является добавление всей логики и модели без использования базы данных. Мы сделаем это, используя переменную, представляющую последовательность пользователей. Для этого нам понадобится:

Besides that, we’ll create a service layer. This is not strictly necessary, but it’s a good practice to have a service layer that’s responsible to get and manipulate the information the controller needs. In our case it is so simple that we’ll omit it, but you can check it on Github.

1. Создать модель (model)

Кроме User, нам понадобится case class для данных отправленных формой (UserFormData), а также object, чтобы иметь дело с формой представления (UserForm), и object для ответа на запросы пользователей (Users queries).

Кроме того, мы создадим service layer. Это не является строго необходимым, но это хорошая практика, иметь сервисный слой, ответственный за получение и манипулирование информацией, которую запросил controller. Сервис достаточно простой, можно взять его на [GitHub](https://github.com/pedrorijo91/play-slick3-steps/blob/master/app/services/UserService.scala).

2. Добавьте контроллеры (controllers)
Теперь пришло время добавить конечные точки(endpoints), на которые приложение будет реагировать(respond).

Создадим class ApplicationController extends Controller и сконфигурируем routes файл.

3. И не забывайте о представлениях (views)

Finally, we’ll need to create the view to our application. The view will display a user creation form, and the existent users list.
Once again, you can check it out on Github.
At this moment you should have something similar to this code

Нам нужно создать представление для нашего приложения. Представление будет отображать форму создания нового пользователя, а также список существующих пользователей.
Что должно быть во вьюшка, можно посмотреть на [GitHub](https://github.com/pedrorijo91/play-slick3-steps/tree/step2/app/views).
В этот момент вы должны иметь что-то похожее на [этот код](https://github.com/pedrorijo91/play-slick3-steps/tree/step2)
