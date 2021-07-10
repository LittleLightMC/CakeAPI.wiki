We are using [KMongo](https://litote.org/kmongo/). To use it by adding following `compileOnly` dependencies into gradle.build script.

```kotlin
compileOnly("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.5.0")
compileOnly("org.jetbrains.kotlinx:kotlinx-serialization-json:1.2.1")
compileOnly("org.litote.kmongo:kmongo-id:4.2.8")
compileOnly("org.litote.kmongo:kmongo-coroutine-serialization:4.2.8")
```

In `pro/darc/cake/module/db/CakeMongo.kt` we provided *kmongo client instance* named `client`(CoroutineClient). Notice that it is using coroutine.

**Example**
```kotlin
import pro.darc.cake.module.db.client

val database = client.getDatabase("qwq") // databases and collections will be created automatically.
val collection = database.getCollection("foo") // getting collection
val collection = database.getCollection<Foo>() // or using type parameter
val result = collection.insertOne(Foo()) // insert into document
```
