The example requests and response bodies stored in a pact file are static. The idea being that the pact file represents a contract that can always be fulfilled if the provider is in the correct state. However, this assumption is not always correct. In some cases, dates and times may need to be relative to the current date and time, and some things like tokens may have a very short life span.

An example of the date issue is a provider which only accepts a date value in the current financial year. As soon as we switch over to a new financial year (or any time period), that pact file can no longer be used.

PactSwift provides the following example generators:

## RandomInt(min: Int, max: Int)

Generates a random integer value between provided `min` and `max` values.

```swift
// DSL
{
  "someInt": ExampleGenerator.RandomInt(min: 0, max: 100) 
}
```

## RandomString(size: Int)

Generates a random string value of the provided size characters.

```swift
// DSL
{
  "someString": ExampleGenerator.RandomString(size: 16)
}
```

## RandomString(regex: String)

Generates a random string value from the provided regular expression.
Use a raw `String` (eg: `#"\d{2}/\d{2,4}"#`) to avoid interpreting special characters.

```swift
// DSL
{
  "someString": ExampleGenerator.RandomString(regex: #"\d{2}[a-z]"#)
}
```

## RandomBool()

Generates a random boolean value.

```swift
// DSL
{
  "someBool": ExampleGenerator.RandomBool()
}
```

## RandomDecimal(digits: Int)

Generates a random decimal value (BigDecimal) with the provided number of digits.

```swift
// DSL
{
  "someDecimal": ExampleGenerator.RandomDecimal(digits: 6)
}
```

## RandomHexadecimal(digits: UInt8)

Generates a random hexadecimal value (String) with the provided number of digits.

```swift
// DSL
{
  "someHex": ExampleGenerator.RandomHexadecimal(digits: 12)
}
```

## RandomUUID()

Generates a random UUID value.

```swift
// DSL
{
  "someUUID": ExampleGenerator.RandomUUID()
}
```

## RandomDate(format: String?)

Generates a Date value from the current date either in ISO format or using the provided format string.

```swift
// DSL
{
  "someDate": ExampleGenerator.RandomDate(format: "dd/MM/yy")
}
```

## RandomTime(format: String?)

Generates a Time value from the current time either in ISO format or using the provided format string.

```swift
// DSL
{
  "someTime": ExampleGenerator.RandomTime(format: "HH:mm")
}
```

## RandomDateTime(format: String?)

Generates a Date and Time (timestamp) value from the current date and time either in ISO format or using the provided format string.

```swift
// DSL
{
  "someDateTime": ExampleGenerator.RandomDateTime(format: "HH:mm - dd/MM")
}
```