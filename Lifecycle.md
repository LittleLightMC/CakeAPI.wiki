## Abstract

CakeAPI provided a method to inject your code into its lifecycle. The method(or function) you inject must be static in JVM, and with no argument to call. Lifecycles inside CakeAPI are also depending on this method, but priority of inside-lifecycle will always nicer(higher) than outside-lifecycle. It means that in every lifecycle, CakeAPI will always be initialized first.

## Examples

Using `pro.darc.cake.core.inject.LifeInject` to annotate your method.

```kotlin
object Foo {
  @LifeInject([LifeCycle.CakeReload, LifeCycle.CakeEnable])
  @JvmStatic
  fun yoo() {
    TODO("Here is your codes")
  }
}
```

There are `5` lifecycles provided right now. Notice that `CakeTest` will only be used in testing.

```kotlin
enum class LifeCycle {
    CakeLoad,
    CakeEnable,
    CakeDisable,
    CakeReload,
    CakeTest,
}
```

You could also provide Priority for it (default `Priority.HIGH`)

```kotlin
@LifeInject([LifeCycle.CakeReload, LifeCycle.CakeEnable], Priority.MID)
```

