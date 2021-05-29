# Version

A struct representing a “semver” version, that is:​ a Semantic Version.

``` swift
public struct Version 
```

> 

## Inheritance

`Codable`, `Comparable`, `Equatable`, `Hashable`, `LosslessStringConvertible`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(_:_:_:pre:build:)`

Create a version object.

``` swift
@inlinable
    public init(_ major: Int, _ minor: Int, _ patch: Int, pre: [String] = [], build: [String] = []) 
```

> 

> 

### `init(major:minor:patch:prereleaseIdentifiers:buildMetadataIdentifiers:)`

Creates a version object.

``` swift
@inlinable
    public init(major: Int, minor: Int, patch: Int, prereleaseIdentifiers: [String] = [], buildMetadataIdentifiers: [String] = []) 
```

> 

> 

### `init?(_:)`

Creates a version object from a string.

``` swift
public init?(_ string: String) 
```

> 

#### Parameters

  - string: The string to parse.

### `init?(_:)`

<dl>
<dt><code>compiler(>=5)</code></dt>
<dd>

``` swift
public init?<S: StringProtocol>(_ string: S) 
```

</dd>
</dl>

### `init?(tolerant:)`

Creates a version object.

``` swift
init?<S: StringProtocol>(tolerant: S) 
```

> 

> 

> 

## Properties

### `major`

The major version.

``` swift
public let major: Int
```

### `minor`

The minor version.

``` swift
public let minor: Int
```

### `patch`

The patch version.

``` swift
public let patch: Int
```

### `prereleaseIdentifiers`

The pre-release identifiers (if any).

``` swift
public let prereleaseIdentifiers: [String]
```

### `buildMetadataIdentifiers`

The build metadatas (if any).

``` swift
public let buildMetadataIdentifiers: [String]
```

### `null`

Represents `0.0.0`

``` swift
public static let null 
```

### `description`

Returns the lossless string representation of this semantic version.

``` swift
public var description: String 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

## Operators

### `==`

Compares the provided versions *without* comparing any build-metadata

``` swift
public static func == (lhs: Version, rhs: Version) -> Bool 
```

### `<`

`1.0.0` is less than `1.0.1`, `1.0.1-alpha` is less than `1.0.1` but
greater than `1.0.0`.

``` swift
public static func < (lhs: Version, rhs: Version) -> Bool 
```

#### Returns

`true` if `lhs` is less than `rhs`
