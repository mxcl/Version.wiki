# Extensions on ClosedRange

## Methods

### `contains(_:)`

``` swift
public func contains(_ version: Version) -> Bool 
```

  - Returns: `true` if the provided Version exists within this range.
  - Important: Returns `false` if `version` has prerelease identifiers unless
    the range *also* contains prerelease identifiers.
