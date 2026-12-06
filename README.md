# Validson

Validson is a small validation library for Scala 3. Derive a validator for a case class, add constraints to its fields, and
get all validation errors together with paths to the invalid values.

It is used by [Sharaf](https://github.com/sake92/sharaf) and cross-built for the JVM, Scala.js, and Scala Native.

## Quick start

Add Validson to your project (replace the version if a newer release is available):

```scala
//> using dep ba.sake::validson:0.24.0
```

Define a case class and its validator:

```scala
import ba.sake.validson.*

case class Registration(name: String, age: Int, tags: Seq[String])

object Registration:
  given Validator[Registration] = Validator
    .derived[Registration]
    .notBlank(_.name)
    .between(_.age, 18, 120)
    .minItems(_.tags, 1)

val registration = Registration(" ", 16, Seq.empty)
val errors = registration.validate
```

`errors` contains every failure:

```scala
Seq(
  ValidationError("$.name", "must not be blank", " "),
  ValidationError("$.age", "must be between [18, 120]", 16),
  ValidationError("$.tags", "must be >= 1", Seq.empty)
)
```

## Constraints

`Validator.derived[T]` recursively validates fields that have a `Validator` available. Chain constraints to add checks:

- **Numbers:** `min`, `max`, `between`, `negative`, `nonPositive`, `positive`, `nonNegative`
- **Strings:** `notEmpty`, `notBlank`, `minLength`, `maxLength`, `exactLength`, `contains`, `matches`, `email`
- **Collections:** `minItems`, `maxItems`, `allItems`
- **Custom checks:** `and(getter, predicate, message)`

For example, `matches` checks the whole string against a regular expression:

```scala
case class Invite(code: String)

object Invite:
  given Validator[Invite] =
    Validator.derived[Invite].matches(_.code, "[A-Z0-9]{8}")
```

Nested case classes and collections are validated recursively. `Option` values are skipped when empty:

```scala
case class Address(postalCode: String)
object Address:
  given Validator[Address] = Validator.derived[Address].notBlank(_.postalCode)

case class Customer(addresses: Option[Seq[Address]])
object Customer:
  given Validator[Customer] = Validator.derived[Customer]
```

Errors include paths such as `$.addresses[0].postalCode`, so they can be returned directly to callers or used to
highlight invalid fields.

## Handling errors

Use `validate` to inspect errors, or `validateOrThrow` when invalid data should raise an exception:

```scala
val errors: Seq[ValidationError] = registration.validate

try
  registration.validateOrThrow
catch
  case e: ValidsonException => println(e)
```

## Links

- [Sharaf](https://github.com/sake92/sharaf), the Scala 3 web framework that uses Validson
- [Published versions on Maven Central](https://central.sonatype.com/artifact/ba.sake/validson_3)
- [Apache 2.0 license](LICENSE)
