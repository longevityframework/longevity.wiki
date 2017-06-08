**_WORK IN PROGRESS_**

## Quick Intro

There are more than enough writeups on using type classes in Scala already. I normally wouldn't bother to write about it, but I will here, for three reasons. First, the usage of type classes in longevity seems unique to me; I haven't seen type classes used quite this way before. Second, I want to write this up as documentation for any future contributors to the longevity project. Third, I'd really like to get your feedback into what I've done here, and hear your thoughts and suggestions about how I might further improve on things. By the way, the second reason listed is why I am writing this on the longevity Wiki - I use this Wiki to document things I think other longevity contributors might find helpful.

## The Old Way

The best way to get started is to look at how things in longevity worked _before_ I introduced the type classes. I'm going to gloss over a lot of stuff here, and even present code anachronistically, (i.e., present code features that never actually lived together in the same commit), so as to keep things simple and avoid bringing up any issues that are not necessary for understanding the case at hand.

### Domain Model Elements

In longevity, we talk a lot about our _domain model_ - these are all the Scala traits and case classes that represent the data we want to persist. We divide these into three categories: _persistent objects_, or the root objects we want to persist in a table or collection; _components_, or elements embedded in our persistent obejcts, and _key values_, or values used to look up our persistent objects. In the companion objects to our persistent classes, we also describe the details of the keys that we can use to look them up by key value. We construct all these types in the same package or subpackages, and annotate them with corresponding longevity annotations. Before type classes, this might have looked something like this:

```scala
package myModel

import longevity.model.annotations._

@persistent
case class User(username: Username, email: Email, fullname: Fullname)

object User {
  val keySet = Set(primaryKey(username), key(email))
}

@keyVal[User]
case class Username(username: String)

@keyVal[User]
case class Email(email: String)

@component
case class Fullname(last: String, first: String)
```

That probably looks quite intuitive to you, aside from the contents of the `User` companion object. The `@persistent` annotation extends the `User` companion object with `longevity.model.PType[User]`, which contains various information about our persistent type that we need in order to do persistence, including creating the database schema, looking up users by key values, and looking up users by query. The `PType` has an abstract `val keySet: Set[Key[User, _]]` that we need to fill in. It also provides methods such as `key` and `primaryKey` to fill those in. Finally, the `@persistent` object creates a `object props` inside `object User`, that contains _properties_, which we can use to reflectively describe the fields of a user. As you can see above, we made use of these properties to define our two keys.

### Domain Model and Longevity Context

Once we get this far, we need to collect all our elements into what used to be called a `longevity.model.DomainModel`. We would do this like so:

```scala
import longevity.model.annotations.domainModel

package object myModel {
  @domainModel object MyDomainModel
}
```

The `@domainModel` annotation would scan the `myModel` package, and all its subpackages, to gather up artifacts describing all the persistents, components, and key values in our model. It would make `MyDomainModel` extend `longevity.model.DomainModel`, and pass in all the artifacts to the `DomainModel` constructor. We then passed on our domain model to a `longevity.context.LongevityContext`:

```scala
import longevity.context.LongevityContext

val myContext = LongevityContext(MyDomainModel)
```

The longevity context builds a handful of tools that you can use to work with your model. The most important of these is the `Repo`, which provides a complete set of persistence operations:

```scala
val repo: longevity.persistence.Repo = myContext.repo
```

### The API Ugly

Now, I'd like to focus in on two repository methods that used to be annoyingly un-typesafe. Most of the other `Repo` methods used to display one of these two problem in an analogous way. I spent a lot of thought, time, and effort trying to improve this situation, but none of the standard OO techniques I am familiar with were any help. First, here's the method for inserting a new persistent object in the database:

```scala
Repo.create[P](p: P)(implicit c: ExecutionContext): Future[PState[P]]
```

One thing that glares at me right now is the hardcoding of Scala futures for an effect. My next major push will be to tackle this, allowing for other effects. Right now, I want to focus on the fact that `P` is **completely untyped**. Due to one of those anachronisms I mentioned before, it never looked quite so bad as it does above, because there was an extra level of indirection in the API that I have also removed. But even if it was hidden a bit, it was just as bad. This is really ugly! If you pass in any object that is not known by your domain model to be a persistent class, then you will get no compiler error, and some kind of runtime exception here.

It used to be that I had the `@persistent` annotation cause the `User` class to extend a no-longer existent `longevity.model.Persistent` class. But I decided it was really completely ugly and untenable to force user classes to extend a trait of a library they are using. Furthermore, while it provided some type safety, it did not actually make the method typesafe, because you could still pass in a `Persistent` that was not known by the domain model!

Let's look at the second repository method that was also causing me nightmares (figuratively speaking):

```scala
Repo.retrieve[P, V <: KeyVal[P, V]](v: V)(implicit c: ExecutionContext): Future[Option[PState[P]]]
```

Here, I faced as similar problem, but chose the stay with my original solution: The `@keyVal` annotation would mark the `Username` class by making it extend `longevity.model.KeyVal[User, Username]`. So here, I was still forcing user classes to extend a library class. And it *still* did not actually provide type safety. Again, `P` might not have been a persistent class that the domain model knew about. And `V <: KeyVal[P, V]` might not have been associated with an actual key that the domain model knew about either. The reason why I chose to leave this `KeyVal` type in, when I pulled the `User` type, is that I had made the following error myself more than once:

```scala
val fopUser = repo.retrieve[User](user) // oops I meant username, not user
```

So I have to note I am glossing over one point here: The `Repo.retrieve` API is actually broken into two parts so as to not force longevity users from explicating the key value type when using retrieve. This is why the above line of code only has one type parameter, but there are two in the `Repo.retrieve` API as I wrote it a bit further up.

## A "Phantom" Type for Domain Models

After some more exposure to type classes, and a good deal of thought, I finally came up with a way that I could overcome these problems. But it's going to take a few steps to get there. The first realization is that I am going to need a type to represent my domain model in type parameter positions in a number of signatures, so the old `@domainModel object MyDomainModel` wasn't going to do it any more. So I changed this `object MyDomainModel` into a `trait MyDomainModel`:

```scala
package myModel

import longevity.model.annotations.domainModel

@domainModel trait MyDomainModel
```

This annotation no longer augments the thing it annotates by making it a `longevity.model.DomainModel`. Instead, it sticks a couple of things into the companion object for `MyDomainModel`. One of those things is what I used to call the `DomainModel` - the thing that contains all the information about the classes in the model the longevity user wants to persist. I renamed this from `DomainModel` to `ModelType` because, type classes. `DomainModel` wasn't really appropriate any more, since this is now something that *describes* the model, instead of being the actual model. The actual model is now the `trait MyModel`.

I make the `ModelType` take the model as a type parameter, and make it implicit, like so:

```scala
object MyModel {
  implicit object modelType extends ModelType[MyModel](/* ... */)
}
```

The `/* ... */` comment above if filled in with lists of persistent types, component types, and key value types that the `@domainModel` macro found while scanning the package and sub-packages. The `LongevityContext` factory method has changed from this (simplified):

```scala
object LongevityContext {
  def apply(domainModel: DomainModel): LongevityContext = ???
}
```

To this:

```scala
object LongevityContext {
  def apply[M](implicit modelType: ModelType[M]): LongevityContext[M] = ???
}
```

And when we call it like so:

```scala
val context = LongevityContext[MyDomainModel]()
```

The implicit `ModelType[M]` is easily found by the compiler in the `MyDomainModel` companion object.

One interesting thing here is that `MyDomainModel` is a sort of "phantom" type, as it is never actually instantiated. It's just a marker type. But it's quite different from what is normally called a phantom type in Scala, as described in many places, including [here](https://blog.codecentric.de/en/2016/02/phantom-types-scala/). Is `MyDomainModel` a phantom type? I don't think so? So what do we call it? I've just been calling it a marker type.

## TODO
## Make Sure the Persistents and Keys are Known to the Domain Model
## Add in the Evidence for Persistents and Keys
## Require Evidence in the Repo API
## Type Holes that Still Exist
