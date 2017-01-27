[перевод](https://www.playframework.com/documentation/2.5.x/ScalaCompileTimeDependencyInjection)

Если вы новичок в compile-time DI или DI вообще, то стоит прочитать руководство Адама Барского [guide to DI in Scala](https://di-in-scala.github.io/), рассматривающий compile-time DI в целом и некоторые вспомогательные провайдеры (helpers provided) библиотекой [Macwire](https://github.com/adamw/macwire). Такой подход легко интегрируется с трэйтами встроенных компонентов, предусмотренных Play.

В приведенных ниже примерах мы покажем, как подключить приложение Play вручную, используя вспомогательные трэйты встроенных компонентов. Читая исходный код трэйдов предоставленных компонентов, должно быть тривиально адаптировать это к другим методам внедрения зависимостей.

# [Точка входа в приложение](https://www.playframework.com/documentation/2.5.x/ScalaCompileTimeDependencyInjection#application-entry-point)

//TODO

# [Обеспечение маршрутизатора (Providing a router)](https://www.playframework.com/documentation/2.5.x/ScalaCompileTimeDependencyInjection#providing-a-router)

//TODO

# Использование других компонентов

Как описано выше, Play предоставляет ряд вспомогательных трэйтов для указания в другие компоненты. Например, если вы хотите использовать модуль сообщений (messages module), вы можете смешать [I18nComponents](https://www.playframework.com/documentation/2.5.x/api/scala/index.html#play.api.i18n.I18nComponents) в ваш торт компонентов (components cake), например, так:

>       import play.api.i18n._
>       
>       class MyComponents(context: Context) extends BuiltInComponentsFromContext(context)
>         with I18nComponents {
>         lazy val router = Router.empty
>       
>         lazy val myComponent = new MyComponent(messagesApi)
>       }
>       
>       class MyComponent(messages: MessagesApi) {
>         // ...
>       }

[источник](https://www.playframework.com/documentation/2.5.x/ScalaCompileTimeDependencyInjection)