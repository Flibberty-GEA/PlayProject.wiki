[перевод](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection)

# Dependency Injection

Внедрение зависимостей является широко используемым шаблон проектирования, который помогает отделить поведение вашего компонентов от резолюции зависимости. Play поддерживает как runtime DI, основанный на [JSR 330](https://jcp.org/en/jsr/detail?id=330) (описано на этой странице) и [compile time DI](https://www.playframework.com/documentation/2.5.x/ScalaCompileTimeDependencyInjection) в Scala.

В случае с runtime DI, граф зависимости создается, вводится и валидируется в рантайме. Если зависимость не может быть найден для определенного компонента, вы не получите сообщение об ошибке, пока вы не запустите приложение.

Play поддерживает [Guice](https://github.com/google/guice) из коробки, но можно подключить и другие варианты реализации JSR 330. [Вики Guice](https://github.com/google/guice/wiki) - большой ресурс для получения дополнительной информации об особенностях Guice и шаблонах проектирования DI в целом.

# Мотивация 

//TODO

# Как это работает

Play предоставляет ряд встроенных компонентов и объявляет их в модулях, таких как [BuiltinModule](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.inject.BuiltinModule). Эти привязки описывают все, что необходимо для создания экземпляра **Application**, в том числе, по умолчанию, маршрутизатор, сгенерированный компилятором маршрутов, который имеет контроллеры внедрённые в конструктор. Эти привязки могут быть переведены на работу с помощью Guice или других фреймворков для выполнения DI.

Команда Play поддерживает модуль Guice, который предоставляет [GuiceApplicationLoader](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.inject.guice.GuiceApplicationLoader). Это делает связывание преобразования для Guice, создает инжектор Guice с этими связками, и запрашивает экземпляр **Application** из инжектора.

Есть также сторонние загрузчики (loaders), которые делают это для других фреймворков, в том числе [Scaldi](https://github.com/scaldi/scaldi-play) и [Spring](https://github.com/remithieblin/play-spring-loader).

В качестве альтернативы, Play предоставляет трэйт [BuiltInComponents](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.BuiltInComponents), который позволяет создавать чистую реализацию на Scala, которая собирает вместе ваше приложение во время компиляции.

Поясним, как настроить привязки (bindings) по умолчанию и загрузчик приложения (application loader) более подробно ниже.

# Объявление runtime DI зависимостей

Если у вас есть компонент, такой как контроллер, и он требует некоторых других компонентов в качестве зависимостей, то он может быть объявлен с помощью [@Inject](https://docs.oracle.com/javaee/7/api/javax/inject/Inject.html) аннотации. Аннотацию **@Inject** можно использовать на полях или на конструкторах. Мы рекомендуем вам использовать её на конструкторах, например:

>       import javax.inject._
>       import play.api.libs.ws._
>       
>       class MyComponent @Inject() (ws: WSClient) {
>         // ...
>       }

Обратите внимание, что аннотация **@Inject** должна находится после имени класса, но до параметров конструктора, и должна иметь круглые скобки.

Кроме того, Guice поставляется с некоторыми другими [видами инъекций](https://github.com/google/guice/wiki/Injections), но инъекции в конструкторе, как правило, наиболее ясны, лаконичны, и тестируемы в Scala, поэтому мы рекомендуем использовать их.

Guice может автоматически создать экземпляр любого класса с **@Inject** конструктора без явного связывания его. Эта функция вызывается [только во временных привязок](https://github.com/google/guice/wiki/JustInTimeBindings) и более подробно описана в документации Guice. Если вам нужно сделать что-то более сложное вы можете объявить пользовательские связывания, как описано ниже.

# Dependency injecting controllers

Есть два способа заставить Play использовать контроллеры внедрения зависимостей.

## Генератор внедренных маршрутов (Injected routes generator)

По умолчанию (с версии 2.5.0), Play будет генерировать маршрутизатор, который будет декларировать все контроллеры, которые он направляет в качестве зависимостей, позволяя вашим контроллерам быть внедрёнными ими.

Чтобы включить генератор маршрутов внедрений, добавьте следующие строки в настройках сборки в **build.sbt**:

> routesGenerator := InjectedRoutesGenerator

При использовании этого генератора, предварение действия (action) с символом **@** принимает особое значение, это означает, что вместо того, чтобы внедрять непосредственно контроллер, будет внедрён **Provider** контроллера. Это делает возможным, например, прототип контроллеров, а также опции для разрыва циклических зависимостей.

## Генератор статических маршрутов (Static routes generator)

Вы можете настроить Play, использовать прошлый (до 2.5.0) генератор  статических маршрутов, который предполагает, что все действия (actions) - статические методы. Чтобы сконфигурировать проект, добавьте следующие строки в **build.sbt**:

> routesGenerator := StaticRoutesGenerator

Мы рекомендуем всегда использовать генератор внедренных маршрутов. Генератор статических маршрутов существует в первую очередь в качестве инструмента для помощи миграции, так чтобы существующие проекты не должны были делать все свои контроллеры не статическими сразу.

При использовании генератора статических маршрутов, вы можете указать, что действие имеет внедренный контроллер предваряя действие с @, например, так:

> GET        /some/path           @controllers.Application.index

# Жизненный цикл компонента

Система внедрения зависимостей управляет жизненным циклом внедряемых компонентов, создавая их по мере необходимости и внедряя их в другие компоненты. Вот как работает жизненный цикл компонента:
* **Новые экземпляры создаются каждый раз, когда требуется компонент.** Если компонент используется более чем один раз, то, по умолчанию, будет создано несколько экземпляров компонента. Если вы хотите только один экземпляр компонента, то вам необходимо пометить его как [singleton](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection#Singletons).
* **Экземпляры создаются лениво, когда они необходимы.** Если компонент никогда не используется другим компонентом, то он не будет создан вообще. Это, как правило, то, что вы хотите. Для большинства компонентов нет никакого смысла создавать их, пока они не нужны. Тем не менее, в некоторых случаях вы хотите загружать компоненты сразу, даже если они не используются другим компонентом. Например, вы можете захотеть послать сообщение удаленной системе или разогреть кэш при запуске приложения. Вы можете заставить компонент быть созданным без немедленно с помощью нетерпеливого связывания ([ eager binding](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection#Eager-bindings)).
* **Экземпляры не очищаются автоматически**, выходя за рамки стандартной сборки мусора. Компоненты будут обнаружены сборщиком мусора, когда они больше ни на кого не ссылаются, но сам фреймворк не делает ничего особенного, чтобы закрыть компонент, как например вызов метода **close**. Тем не менее, Play предоставляет особый тип компонента, который называется **ApplicationLifecycle**, который позволяет зарегистрировать компоненты, как кандидаты на выключение, [когда приложение останавливается](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection#Stopping/cleaning-up).

# Singletons

Иногда вы можете иметь компонент, который содержит некоторое состояние, например, кэш, или соединение с внешним ресурсом, или компонент может быть дорогим для создания. В этих случаях может быть важно, чтобы был только один экземпляр этого компонента. Это может быть достигнуто с помощью аннотации [@Singleton](https://docs.oracle.com/javaee/7/api/javax/inject/Singleton.html):

>       import javax.inject._
>       
>       @Singleton
>       class CurrentSharePrice {
>         @volatile private var price = 0
>       
>         def set(p: Int) = price = p
>         def get = price
>       }

# Остановка / очистка

Некоторые компоненты, возможно, должны быть очищены, когда Play выключается, например, чтобы остановить пул потоков. Play предоставляет компонент [ApplicationLifecycle](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.inject.ApplicationLifecycle), который может использоваться для регистрации хуков (**hooks**), чтобы остановить ваш компонент, когда Play выключается:

>       import scala.concurrent.Future
>       import javax.inject._
>       import play.api.inject.ApplicationLifecycle
>       
>       @Singleton
>       class MessageQueueConnection @Inject() (lifecycle: ApplicationLifecycle) {
>         val connection = connectToMessageQueue()
>         lifecycle.addStopHook { () =>
>           Future.successful(connection.stop())
>         }
>       
>         //...
>       }

**ApplicationLifecycle** остановит все компоненты в обратном порядке от того, когда они были созданы. Это означает, что любые компоненты, от которых вы зависите, могут быть по-прежнему безопасно использованы в стоп-хуке ваших компонентов. Так как вы зависимы от них, они должны были быть созданы, прежде чем ваш компонент, и, следовательно, не будут остановлены, после того, как ваш компонент будет остановлен.

Примечание: Очень важно убедиться, что все компоненты, которые регистрируют стоп-хук являются singleton'ами. Любые компоненты, не являющиеся singleton, которые регистрируют стоп-хуки потенциально могут быть источниками утечки памяти, так как новый стоп-хук будет зарегистрирован каждый раз, когда создается компонент.

# Предоставление пользовательских привязок (custom bindings)

Это считается хорошей практикой определять трэйт для компонента, а делать другие классы зависимыми от этого трэйта, а не реализации компонента. Делая это, вы можете вводить различные реализации, например, внедрять реализацию мока при тестировании приложения.

В этом случае система DI должена знать, какая реализация должна быть связана с этим трэйтом. Способ. который мы рекомендуем вам объявить связь, зависит от того, какое приложение Play вы пишите: для конечного пользователя Play, или если вы пишете библиотеку, которую используют другие приложения Play.

## Play applications

Хотя Play действительно обеспечивает API связывания (binding), этот API несколько ограничено, и не позволит вам в полной мере воспользоваться силой фреймворка, который вы используете.

Поскольку Play обеспечивает поддержку Guice из коробки, приведенные ниже примеры показывают, как обеспечить привязки с Guice.

### Binding annotations

Самый простой способ связать реализацию с интерфейсом является использование аннотаций Guice [@ImplementedBy](https://google.github.io/guice/api-docs/latest/javadoc/index.html?com/google/inject/ImplementedBy.html). Например:

>       import com.google.inject.ImplementedBy
>       
>       @ImplementedBy(classOf[EnglishHello])
>       trait Hello {
>         def sayHello(name: String): String
>       }
>       
>       class EnglishHello extends Hello {
>         def sayHello(name: String) = "Hello " + name
>       }

### Programmatic bindings

В некоторых более сложных ситуациях, вы можете захотеть обеспечить более сложные привязки, например, когда у вас есть несколько реализаций одного трэйта, которые обозначены [@Named](https://docs.oracle.com/javaee/7/api/javax/inject/Named.html) аннотациями. В этих случаях, вы можете реализовать собственный модуль Guice:

>       import com.google.inject.AbstractModule
>       import com.google.inject.name.Names
>       
>       class Module extends AbstractModule {
>         def configure() = {
>       
>           bind(classOf[Hello])
>             .annotatedWith(Names.named("en"))
>             .to(classOf[EnglishHello])
>       
>           bind(classOf[Hello])
>             .annotatedWith(Names.named("de"))
>             .to(classOf[GermanHello])
>         }
>       }

Если вы назовёте этот модуль **Module** и поместите его в корневой пакет, он будет автоматически зарегистрирован Play. В качестве альтернативы, если вы хотите дать ему другое имя или поместить его в другой пакет, вы можете зарегистрировать его с помощью Play, присоединяя его полное имя класса в список **play.modules.enabled** в **application.conf**:

> play.modules.enabled += "modules.HelloModule"

You can also disable the automatic registration of a module named Module in the root package by adding it to the disabled modules:
Вы также можете отключить автоматическую регистрацию модуля с именем Module в корневом пакете, добавив его к отключенным модулям:

> play.modules.disabled += "Module"

### Configurable bindings

Иногда вы можете захотеть прочитать Play **Configuration** или использовать **ClassLoader** при настройке Guice привязок. Вы можете получить доступ к этим объектам, добавляя их в конструктор вашего модуля.

В приведенном ниже примере, биндинг **Hello** для каждого языка считывается из конфигурационного файла. Это позволяет новые связки **Hello** добавлять путем добавления новых параметров в файле **application.conf**.

>       import com.google.inject.AbstractModule
>       import com.google.inject.name.Names
>       import play.api.{ Configuration, Environment }
>       
>       class Module(
>                     environment: Environment,
>                     configuration: Configuration) extends AbstractModule {
>         def configure() = {
>           // Expect configuration like:
>           // hello.en = "myapp.EnglishHello"
>           // hello.de = "myapp.GermanHello"
>           val helloConfiguration: Configuration =
>           configuration.getConfig("hello").getOrElse(Configuration.empty)
>           val languages: Set[String] = helloConfiguration.subKeys
>           // Iterate through all the languages and bind the
>           // class associated with that language. Use Play's
>           // ClassLoader to load the classes.
>           for (l <- languages) {
>             val bindingClassName: String = helloConfiguration.getString(l).get
>             val bindingClass: Class[_ <: Hello] =
>               environment.classLoader.loadClass(bindingClassName)
>                 .asSubclass(classOf[Hello])
>             bind(classOf[Hello])
>               .annotatedWith(Names.named(l))
>               .to(bindingClass)
>           }
>         }
>       }

Примечание: В большинстве случаев, если вам нужно получить доступ к **Configuration** при создании компонента, вы должны вводить объект **Configuration** в сам компонент или в поставщика (**Provider**) компонента. После этого вы можете прочитать **Configuration** при создании компонента. Вы, как правило, не должны читать **Configuration** при создании привязки для компонента.

### Eager bindings

В приведенном выше коде, новые объекты **EnglishHello** и **GermanHello** будут создаваться каждый раз, когда они используются. Если вы хотите создавать эти объекты один раз, возможно, потому, что они дорогие для создания, то вы должны использовать аннотацию **@Singleton**, как [описано выше](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection#Singletons). Если вы хотите создать их один раз, а также создать их сразу, когда приложение запускается, а не лениво, когда они необходимы, то вы можете связывать используя [eager singleton](https://github.com/google/guice/wiki/Scopes#eager-singletons) Guice.

>       import com.google.inject.AbstractModule
>       import com.google.inject.name.Names
>       
>       class Module extends AbstractModule {
>         def configure() = {
>       
>           bind(classOf[Hello])
>             .annotatedWith(Names.named("en"))
>             .to(classOf[EnglishHello]).asEagerSingleton
>       
>           bind(classOf[Hello])
>             .annotatedWith(Names.named("de"))
>             .to(classOf[GermanHello]).asEagerSingleton
>         }
>       }

Нетерпеливые синглтоны можно использовать для запуска сервисов при запуске приложения. Они часто сочетаются с [хуком выключения](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection#Stopping/cleaning-up), так что сервисы могут очистить свои ресурсы, когда приложение останавливается.

## Play libraries

[//TODO](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection#play-libraries)

## Исключение модулей

Если есть модуль, который вы не хотите загружать, вы можете исключить его, присоединяя его к свойству **play.modules.disabled** в **application.conf**:

> play.modules.disabled += "play.api.db.evolutions.EvolutionsModule"

# Управление циклическими зависимостями

Циклические зависимости возникают, когда один из ваших компонентов зависит от другого компонента, который зависит от исходного компонента (прямо или косвенно). Например:

>       import javax.inject.Inject
>       
>       class Foo @Inject() (bar: Bar)
>       class Bar @Inject() (baz: Baz)
>       class Baz @Inject() (foo: Foo)

В этом случае **Foo** зависит от **Bar**, который зависит от **Baz**, который зависит от **Foo**. Таким образом, вы не сможете создать экземпляр любого из этих классов. Вы можете обойти эту проблему с помощью **Provider**:

>       import javax.inject.{ Inject, Provider }
>       
>       class Foo @Inject() (bar: Bar)
>       class Bar @Inject() (baz: Baz)
>       class Baz @Inject() (foo: Provider[Foo])

Как правило, циклические зависимости могут быть урегулированными путем расчленения ваших компонентов на более атомарные, или найти более обособленный компонент для биндинга. Распространенной проблемой является зависимость от **Application**. Когда ваш компонент зависит от **Application**, это говорит, что ему нужно полное приложение целиком, чтобы делать свою работу; как правило, это не так. Ваши зависимости должны быть от более обособленных компонентов (например, **Environment**), которые имеют специальные функции нужные вам. В крайнем случае вы можете обойти эту проблему путем введения **Provider[Application]**.

# Дополнительно: Наследование (extending) от GuiceApplicationLoader

Внедрение зависимостей в рантайме в Play являются загруженными изначально (bootstrapped) классом [GuiceApplicationLoader](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.inject.guice.GuiceApplicationLoader). Этот класс загружает все модули, подает модули в Guice, а затем использует Guice для создания приложения. Если вы хотите контролировать, как Guice инициализирует приложение, то вы можете наследовать класс **GuiceApplicationLoader**.

Есть несколько методов, которые можно переопределить, но вам, как правило, хотите переопределить метод **builder**. Этот метод считывает [ApplicationLoader.Context](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.ApplicationLoader$$Context) и создает [GuiceApplicationBuilder](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.inject.guice.GuiceApplicationBuilder). Ниже вы можете увидеть стандартную реализацию для **builder**, которую вы можете изменить так как вам нужно. Вы можете узнать, как использовать **GuiceApplicationBuilder** в разделе о [тестировании с Guice](https://www.playframework.com/documentation/2.5.x/ScalaTestingWithGuice).

>       import play.api.ApplicationLoader
>       import play.api.Configuration
>       import play.api.inject._
>       import play.api.inject.guice._
>       
>       class CustomApplicationLoader extends GuiceApplicationLoader() {
>         override def builder(context: ApplicationLoader.Context): GuiceApplicationBuilder = {
>           val extra = Configuration("a" -> 1)
>           initialBuilder
>             .in(context.environment)
>             .loadConfig(extra ++ context.initialConfiguration)
>             .overrides(overrides(context): _*)
>         }
>       }

Когда вы переопределяете [ApplicationLoader](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.ApplicationLoader) вам нужно сообщить Play. Добавьте следующий параметр к **application.conf**:

> play.application.loader = "modules.CustomApplicationLoader"

Вы не ограничены использованием Guice для внедрения зависимостей. Переопределяя **ApplicationLoader** вы можете взять под свой контроль, как инициализировать приложение. Узнайте больше в [следующем разделе](https://www.playframework.com/documentation/2.5.x/ScalaCompileTimeDependencyInjection) о DI во время компиляции.

[источник](https://www.playframework.com/documentation/2.5.x/ScalaDependencyInjection)