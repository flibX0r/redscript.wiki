# Native Types


## Logical Types

| Keyword | Type                     | Values                                            |
|:-------:|--------------------------|---------------------------------------------------|
| `Bool`  | Boolean logic type       | `true`<br/>`false`                                |
| `EBOOL` | Enum-based nullable bool | `UNINITIALZED = 0`<br/>`FALSE = 1`<br/>`TRUE = 2` |

`EBOOL` seems to only be used by the Cooldown system and as a `m_isInitialized` field in `class ScriptedPuppetPS`
(presumably legacy code from older RED engine games)


## Integer Types

| Keyword    | Type                      | Range                                   |
|:----------:|---------------------------|-----------------------------------------|
|~~`Int8`~~  |~~8-bit Signed Integer~~   | *Currently unsupported by the compiler* |
|~~`Uint8`~~ |~~8-bit Unsigned Integer~~ | *Currently unsupported by the compiler* |
|~~`Int16`~~ |~~16-bit Signed Integer~~  | *Currently unsupported by the compiler* |
|~~`Uint16`~~|~~16-bit Unsigned Integer~~| *Currently unsupported by the compiler* |
|  `Int32`   | 32-bit Signed Integer     | `−2,147,483,648` to `2,147,483,647`     |
|  `Uint32`  | 32-bit Unsigned Integer   | `0` to `4,294,967,295`                  |
|  `Int64`   | 64-bit Signed Integer     | `−9,223,372,036,854,775,808` to `9,223,372,036,854,775,807` |
|  `Uint64`  | 64-bit Unsigned Integer   | `0` to `18,446,744,073,709,551,615`     |


## Floating-Point Types

| Keyword | Type                    | Range                                             |
|---------|-------------------------|---------------------------------------------------|
| `Float` | 32-bit Single-Precision | 6-9 significant decimal digits ([more info][1])   |
| `Double`| 64-bit Double-Precision | 15-17 significant decimal digits ([more info][2]) |

[1]: https://en.wikipedia.org/wiki/Single-precision_floating-point_format
[2]: https://en.wikipedia.org/wiki/Double-precision_floating-point_format


## Literal Types

| Keyword     | Type                         | Prefix | Example                   |
|-------------|------------------------------|-----|------------------------------|
| `String`    | Mutable character string     |     | `"Hello world"`              |
| `CName`     | Non-mutable character string | `n` | `n"VehicleComponent"`        |
| `ResRef`    | Resource reference path      | `r` | `r"base\\movies\\misc\\distraction_generic.bk2"` |
| `TweakDBID` | TweakDB Record ID            | `t` | `t"Items.RequiredItemStats"` |

`String` values are stored internally as a null-terminated character array, unfortunately the bytecode doesn't support accessing the individual characters as an array.

`CName` values are stored in-engine as a [64-bit hash key][1] to a interned string pool. Class, function and field names are stored in the CName pool, so any methods that need a dynamic reference a scripted component will use a `CName` value.

`ResRef` values are similar to `CName` values, except they specifically refer to archive resource files and presumably use a separate optimized string pool. Unlike `CName`, `ResRef` doesn't have any defined operators.

`TweakDBID` is used as the primary key for all `*_Record` types stored in TweakDB, the engine's internal database.
They are represented internally using a composite hash key made from:
 - A [CRC-32 hash][2] of the record's name,
 - A byte storing the name length, and
 - 3 bytes for storing the offset of a value within that record



[1]: https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function#FNV-1a_hash
[2]: https://en.wikipedia.org/wiki/Cyclic_redundancy_check#CRC-32_algorithm


## DateTime Types

| Keyword    | Type                                                        |
|:----------:|-------------------------------------------------------------|
|`GameTime`  | Stores in-game time as an integer number of seconds         |
|`EngineTime`| Stores real-world time as a floating-type number of seconds |


## Other Types

| Keyword    | Type                                                   |
|:----------:|--------------------------------------------------------|
| `Variant`  | A dynamic type that can store any other type           |

## Operators

The RED4 scripting runtime implements most operators as native functions (presumably for speed purposes).
Only the equals&nbsp;`==` and not equals&nbsp;`!=` operators are implemented in bytecode.
The redscript compiler provides a number of operator symbols as shorthand.

This table lists the available operators (in precedence block order) and what types support them.

| Type                  | Symbol | Logical | Integer | Float   | String  |  CName  | TweakDBID |  Time   |
|:----------------------|:------:|:-------:|:-------:|:-------:|:-------:|:-------:|:---------:|:-------:|
| Negate                |  `-`   |    -    | &check; | &check; |    -    |    -    |     -     |    -    |
| Logical Not           |  `!`   | &check; |    -    |    -    |    -    |    -    |  &check;¹ |    -    |
| Bitwise Not           |  `~`   |    -    | &check; |    -    |    -    |    -    |     -     |    -    |
|                       |        |         |         |         |         |         |           |         |
| Multiplication        |  `*`   |    -    | &check; | &check; | &check;²|    -    |     -     | &check;³|
| Division              |  `/`   |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| [Modulo][1]           |  `%`   |    -    | &check; | &check; |    -    |    -    |     -     |    -    |
|                       |        |         |         |         |         |         |           |         |
| Addition              |  `+`   |    -    | &check; | &check; | &check;⁴| &check;⁵|  &check;⁵ | &check;³|
| Subtraction           |  `-`   |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
|                       |        |         |         |         |         |         |           |         |
| Less Than             |  `<`   |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| Less Than or Equal    |  `<=`  |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| Greater Than          |  `>`   |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| Greater Than or Equal |  `>=`  |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
|                       |        |         |         |         |         |         |           |         |
| Equals                |  `==`  | &check; | &check; | &check; | &check; | &check; |  &check;  | &check;⁶|
| Not Equals            |  `!=`  | &check; | &check; | &check; | &check; | &check; |  &check;  | &check;⁶|
|                       |        |         |         |         |         |         |           |         |
| Logical And           |  `&&`  | &check; |    -    |    -    |    -    |    -    |     -     |    -    |
| Logical Or            | `\|\|` | &check; |    -    |    -    |    -    |    -    |     -     |    -    |
| Bitwise And           |  `&`   |    -    | &check; |    -    |    -    |    -    |     -     |    -    |
| Bitwise Or            | `\|`   |    -    | &check; |    -    |    -    |    -    |     -     |    -    |
| Bitwise Xor           |  `^`   |    -    | &check; |    -    |    -    |    -    |     -     |    -    |
|                       |        |         |         |         |         |         |           |         |
| Assign                |  `=`   | &check; | &check; | &check; | &check; | &check; |  &check;  | &check; |
| Assign Add            |  `+=`  |    -    | &check; | &check; | &check; |    -    |  &check;  | &check;³|
| Assign Subtract       |  `-=`  |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| Assign Multiply       |  `*=`  |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| Assign Divide         |  `/=`  |    -    | &check; | &check; |    -    |    -    |     -     | &check;³|
| Assign Bitwise And    |  none⁷ |    -    | &check; |    -    |    -    |    -    |     -     |    -    |
| Assign Bitwise Or     |  none⁷ |    -    | &check; |    -    |    -    |    -    |     -     |    -    |

### Notes
 1. The Logical Not `!` operator for `TweakDBID` returns `!TDBID.IsValid(a)`
 2. Strings can be multiplied by an `Int32` to repeat the string:
    ```swift
    public static func OperatorMultiply(a: String, count: Int32) -> String
    ```
 3. `GameTime` and `EngineTime` can be multiplied and divided by `float`.<br/>`GameTime` can have `Int32` seconds added and subtracted.<br/>`EngineTime` can have `float` seconds added, subtracted and compared to it.
 4. `String` addition is [concatenation][2]. There are native functions to allow most types can be concatenated with `String`
 5. `CName` and `TweakDBID` addition is [concatenation][2] (and presumably involves some kind of internal lookup to a known value)
 6. The redscript compiler doesn't currently support the `==` and `!=` symbols for the `CName` type, use the `Equals(a,b)` and `NotEquals(a,b)` intrinsic functions for now.
 7. These functions aren't currently supported by symbol, but native functions exist for each integer type:
    ```swift
    public static native func OperatorAssignAnd(out a: Uint64, b: Uint64) -> Uint64
    public static native func OperatorAssignOr(out a: Uint64, b: Uint64) -> Uint64
    ```

[1]: https://en.wikipedia.org/wiki/Modulo_operation
[2]: https://en.wikipedia.org/wiki/Concatenation
