[перевод](https://di-in-scala.github.io/)

//TODO

## Составление модулей (Composing modules)

Модули могут быть объединены с помощью композиции, то есть вы можете использовать вложенные (nest) модули в качестве членов и использовать зависимости установленные в вложенных модулях для указания (wire) объектов.

Например, мы можем добавить плагин к нашему приложению управления поездом, который позволит сбор статистики:

>       package stats {
>         class LoadingStats(trainLoader: TrainLoader)
>         class ShuntingStats(trainShunter: TrainShunter)
>       
>         class StatsModule(
>                            shuntingModule: ShuntingModule,
>                            loadingModule: LoadingModule) {
>       
>           import shuntingModule._
>           import loadingModule._
>       
>           lazy val loadingStats = wire[LoadingStats]
>           lazy val shuntingStats = wire[ShuntingStats]
>         }
>       }

Обратите внимание, операторы **import**, которые биндят какие-либо зависимости, определенны в вложенных модулях в область видимости (into scope).

Это может быть дополнительно сокращено с помощью экспериментальной аннотации **@Module** для модуля **traits**/ **classes**; члены вложенных модулей с этой аннотацией будут учитываться автоматически во время проводки (wiring):

>       package loading {
>         @Module
>         trait LoadingModule { ... }
>       }
>       
>       package shunting {
>         @Module
>         trait ShuntingModule { ... }
>       }
>       
>       package stats {
>         class LoadingStats(trainLoader: TrainLoader)
>         class ShuntingStats(trainShunter: TrainShunter)
>       
>         class StatsModule(
>                            shuntingModule: ShuntingModule,
>                            loadingModule: LoadingModule) {
>       
>           lazy val loadingStats = wire[LoadingStats]
>           lazy val shuntingStats = wire[ShuntingStats]
>         }
>       }

В этом случае никакой импорт не требуется.

//TODO

[источник](https://di-in-scala.github.io/)