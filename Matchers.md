More information about Pact Matching concepts can be found at [https://docs.pact.io/getting_started/matching/](https://docs.pact.io/getting_started/matching/).

## `Matcher.DecimalLike(_:)`

Defines the value expected to be returned from the server as a `Decimal`.  
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
["amount": Matcher.DecimalLike(123.45)]

// JSON from the provider should return a `Decimal`, MockServer will return: 
{ 
  "amount": 123.45
}
```

## `Matcher.EachLike(_:min:max:)`

Defines the value expected to be returned by the provider as an `Array` of type defined in the declaration.  
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
["object": Matcher.EachLike("Teapot"), min: 2]

// JSON from provider should return an array of `String`, MockServer will return: 
{ 
  "object": ["Teapot", "Teapot"]
}
```

## `Matcher.EqualTo(_:)`

Defines the exact value (and type) expected to be returned by the provider.  
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
["amount": Matcher.EqualTo(5231)]

// JSON from provider should return `Int` 5231, MockServer will return: 
{ 
  "amount": 5231
}
```

## `Matcher.IncludesLike(_:)`

Defines a Pact matcher that expects a set of values included in the returned `String`.
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
["sentence": Matcher.IncludesLike("I'm", "a", "Teapot", combine: .OR, generate: "I'm such a big Teapot")]

// JSON from provider should return a `String` with the provided keywords, MockServer will return: 
{ 
  "sentence": ["I'm such a big Teapot"]
}
```

## `Matcher.IntegerLike(_:)`

Defines the value expected to be returned by the provider is of type `Int`.
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
["amount": Matcher.IntegerLike(123)]

// JSON from provider should return an `Int`, MockServer will return: 
{ 
  "amount": 123
}
```

## `Matcher.RegexLike(_:term:)`

Defines the value and term to validate expected to be returned by the provider.
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
["date": Matcher.RegexLike("2020-12-31", term: "\\d{4}-\\d{2}-\\d{2}")]

// JSON from provider should return a `String` fitting the Regex term, MockServer will return: 
{ 
  "date": "2020-12-31"
}
```

## `Matcher.SomethingLike(_:)`

Defines the type to be returned by the provider.
Provided value is the value used as an example and that MockService will return when running your unit tests.

Example:
```swift
// DSL: 
[
  "object": Matcher.SomethingLike("Teapot"),
  "amount": Matcher.SomethingLike(1)
]

// JSON from provider should return a `String` and an `Int`, MockServer will return: 
{ 
  "object": "Teapot",
  "amount": 1
}
```