Источник [тут](http://pedrorijo.com/blog/play-slick/)

Создание приложения Play с Slick с нуля
Список програмного обеспечения, которое вам нужно иметь на вашем компьютере:
* Scala;
* SBT;
* Activator (не обязательно, но приятно для получения шаблона Play приложения);
* MySQL в качестве базы данных

После установки, убедитесь, что у вас запущен сервер MySQL, и есть база данных с именем playScalaSlickExample (вы можете выбрать другое имя, позже будет описано, как его изменить).

# Создание веб-приложения

Теперь пришло время, чтобы начать создавать наше приложение. Самый простой способ сделать это:
> activator new application-name play-scala

указав ваше имя приложения путем замены application-name желаемым именем. 
Если вы решили не устанавливать Activator, вы можете создать проект SBT вручную, добавив зависимости и [правильную структуру папок](https://www.playframework.com/documentation/2.0/Anatomy).

В этот момент вы должны иметь базовый шаблон, что-то вроде [этого](https://github.com/pedrorijo91/play-slick3-steps/tree/step1)
Следующим шагом является добавление всей логики и модели без использования базы данных. Мы сделаем это, используя переменную, представляющую последовательность пользователей. Для этого нам понадобится:

Besides that, we’ll create a service layer. This is not strictly necessary, but it’s a good practice to have a service layer that’s responsible to get and manipulate the information the controller needs. In our case it is so simple that we’ll omit it, but you can check it on Github.

**1) Создать модель (model)**

Кроме User, нам понадобится case class для данных отправленных формой (UserFormData), а также object, чтобы иметь дело с формой представления (UserForm), и object для ответа на запросы пользователей (Users queries).

Кроме того, мы создадим service layer. Это не является строго необходимым, но это хорошая практика, иметь сервисный слой, ответственный за получение и манипулирование информацией, которую запросил controller. Сервис достаточно простой, можно взять его на [GitHub](https://github.com/pedrorijo91/play-slick3-steps/blob/master/app/services/UserService.scala).

**2) Добавьте контроллеры (controllers)**

Теперь пришло время добавить конечные точки(endpoints), на которые приложение будет реагировать(respond).

Создадим class ApplicationController extends Controller и сконфигурируем routes файл.

**3) И не забывайте о представлениях (views)**

Нам нужно создать представление для нашего приложения. Представление будет отображать форму создания нового пользователя, а также список существующих пользователей.

Что должно быть во вьюшка, можно посмотреть на [GitHub](https://github.com/pedrorijo91/play-slick3-steps/tree/step2/app/views).
В этот момент вы должны иметь что-то похожее на [этот код](https://github.com/pedrorijo91/play-slick3-steps/tree/step2)

# Хранение данных

Это была первая часть. Теперь пришло время, чтобы настроить базу данных для нашего приложения. Давайте рассмотрим каждый шаг:

**0) Объявление зависимостей (Declare dependencies).**

Конечно, сначала мы должны объявить некоторые зависимости для использования slick, play-slick, и MySQL. Добавьте эти 3 зависимости к вашему build.sbt
>  "mysql" % "mysql-connector-java" % "5.1.34"
>  "com.typesafe.play" %% "play-slick" % "1.1.0"
>  "com.typesafe.play" %% "play-slick-evolutions" % "1.1.0"

Кроме того, если у вас в build.sbt уже объявлена зависимость JDBC, удалить её, или это вызовет некоторые ошибки при компиляции.

**1) Добавьте настройки в conf/application.conf**

 Whatever the name you choose to the database (if you prefer other name to playScalaSlickExample), make sure it exists before starting the application.

Нам необходимо указать, каким образом play application подключается к базе данных. Следующие строки определяют драйвер базы данных, в этом случае MySQL, а также ее пользователя и пароль. Как бы вы не назвали вашу БД (если вы предпочитаете можете указать другое название, а не playScalaSlickExample), убедитесь, что эта БД существует перед запуском приложения.
> slick.dbs.default.driver = "slick.driver.MySQLDriver$"
> slick.dbs.default.db.driver = "com.mysql.jdbc.Driver"
> slick.dbs.default.db.url = "jdbc:mysql://localhost/playScalaSlickExample"
> slick.dbs.default.db.user = "root"
> slick.dbs.default.db.password = "пароль вашего рута, если он есть"

**2) Интеграция наших models со slick**

Теперь пришло время, чтобы преобразовать наши модели для гладких объектов, т.е. предоставить информацию для скользким для сопоставления между классами и таблицами.

В нашем случае, мы хотим сопоставить класс пользователей / экземпляров. Наш случай класс не будет страдать каких-либо изменений, но нам нужно создать еще один класс, который говорит скользким, как отобразить. Я хотел бы назвать те классы, что-то вроде XTableDef, где Х представляет собой название модели (кейс) класса, но вы можете дать им разные имена.
Now it’s time to convert our models to slick objects, i.e. provide information for slick to map between classes and tables.

In our case, we want to map the User class/instances. Our case class will suffer no changes, but we need to create another class that tells slick how to map. I like to name those classes something like XTableDef, where X is the name of the model (case) class, but you can give them different names.

