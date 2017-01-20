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

Теперь пришло время преобразовать наши модели в slick объекты, т.е. предоставить информацию для slick для сопоставления(маппинга) между классами и таблицами.

В нашем случае, мы хотим сопоставить(case) класс/экземпляры User. Наш case class не будет подвергаться каким-либо изменениям, но нам нужно создать еще один класс, который скажет slick, как мапить. Я хотел бы назвать такие классы, как-то вроде XTableDef, где Х представляет собой название модели (case) класса, но вы можете дать им другие имена.

Создадим UserTableDef.scala

Отметим, что O.PrimaryKey и O.AutoInc указывают Slick, что столбец ID является первичным ключом, и он должен инкрементироваться на самой БД.

Теперь мы должны адаптировать наш Users object, который был использован, чтобы сделать запросы.

Чтобы получить объект базы данных(database object), мы можем добавить в object Users.scala
> val dbConfig = DatabaseConfigProvider.get[JdbcProfile](Play.current)

Мы также должны создать запрос к таблице(table query). Этот объект(table query object) будет мапить в таблицу, то есть все запросы выполняются с помощью этого объекта
> val users = TableQuery[UserTableDef]

Теперь переделаем методы для использования базу данных вместо того чтобы хранить всех пользователей в памяти. Это изменит сигнатуру методов, что приводет к изменениям в сервисах(service) и, возможно, контроллерах(controllers). Все изменения каснуться object Users.scala

**3) Добавим database evolution**


Play evolutions include a Ups and a Downs sections. The Downs section can be applied if Play thinks something went wrong and needs to rollback. You can disable this feature - may be danger to have downs in production - in the configurations with

Database evolutions позволяют описывать миграции при добавлении новых таблиц, изменять их или удалить некоторые из них. Так как база данных должна быть пустой на данный момент, эволюция позаботиться о добавлении таблицы пользователя (User table).

[Play evolutions](https://www.playframework.com/documentation/2.4.x/Evolutions) включают в себя Ups и Downs sections. Downs section может быть применен, если Play думает, что что-то пошло не так и нужно откатить. Вы можете отключить эту функцию (может быть опасно иметь спады(downs) в продакшене) в настройках conf/application.conf
> play.evolutions.autoApplyDowns=false


Сценарии эволюции(evolution scripts) должны находиться в каталоге conf/evolutions/%databaseName% с утверждённым названием скрипта 1.sql, увеличивающимся для каждой эволюции. Play отслеживает, какие эволюций уже применялись в таблице под названием play_evolutions.

Наш эволюционный сценарий 1.sql

# Поиграй с этим :)

Теперь все должно подниматься и работать! [Финальная версия](https://github.com/pedrorijo91/play-slick3-steps/tree/step3) доступна на Github в случае, если вы хотите кое-что проверить.

Проверяйте на localhost:900