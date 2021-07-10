We are using [KMongo](https://litote.org/kmongo/). To use it by adding following `compileOnly` dependencies into gradle.build script.

```kotlin
compileOnly("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.5.0")
compileOnly("org.jetbrains.kotlinx:kotlinx-serialization-json:1.2.1")
compileOnly("org.litote.kmongo:kmongo-id:4.2.8")
compileOnly("org.litote.kmongo:kmongo-coroutine-serialization:4.2.8")
```

In `pro/darc/cake/module/db/CakeMongo.kt` we provided *kmongo client instance* named `client`(CoroutineClient). Notice that it is using coroutine and kotlinx serializer.

**Example**
```kotlin
import pro.darc.cake.module.db.client

val database = client.getDatabase("qwq") // databases and collections will be created automatically.
val collection = database.getCollection("foo") // getting collection
val collection = database.getCollection<Foo>() // or using type parameter
val result = collection.insertOne(Foo()) // insert into document
```

### Primary Key

You could add key field onto your schema class:

```kotlin
@Serializable
data class Foo(
    @SerialName("_id") val key: @Contextual Id<Foo> = newId(),
)
```

`@Contextual` was required.

### Serializers
Default serializers provided:

- OfflinePlayerSerializer
- WorldSerializer
- LocationSerializer

And serializers using Bukkit Configuaration Serializer:

- AttributeModifierSerializer
- BlockVectorSerializer
- BoundingBoxSerializer
- ColorSerializer
- FireworkEffectSerializer
- ItemStackSerializer
- PatternSerializer
- PotionEffectSerializer
- VectorSerializeYou

You could create serializer for any classes implemented full Bukkit Configuration Serialable Interface(included serialize and deserialze) easily:

```kotlin
object FooSerializer: YAMLConfigurationBasedSerializer<Foo>(Foo::class.java)
```

To use the serializers you need to add `UseSerializers` annotation for the file:
```kotlin
@file:UseSerializers(OfflinePlayerSerializer::class)
```

### Advance
`client` instance will always lazy. So it will not try to connect database if no addon accessed it.