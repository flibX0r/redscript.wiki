# Redscript Types

## Logical Types

| Keyword | Type                    | Usage                               |
|---------|-------------------------|-------------------------------------|
| `Void`  | None                    | For functions without a return type |
| `Bool`  | Boolean logic type      | `true` `false`                      |

## Numeric Types

| Keyword | Type                    | Range                               |
|---------|-------------------------|-------------------------------------|
| `Int32` | 32-bit Signed Integer   | `−2,147,483,648` to `2,147,483,647` |
| `Int64` | 64-bit Signed Integer   | `−9,223,372,036,854,775,808` to `9,223,372,036,854,775,807` |
| `Uint32`| 32-bit Unsigned Integer | `0` to `4,294,967,295`              |
| `Uint64`| 64-bit Unsigned Integer | `0` to `18,446,744,073,709,551,615` |
| `Float` | Single-Precision Floating-Point | 6-9 significant decimal digits ([more info][1])   |
| `Double`| Double-Precision Floating-Point | 15-17 significant decimal digits ([more info][2]) |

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

`CName` values are stored as a [64-bit hash key][1] to a interned string pool. Class, function and field names are stored in the CName pool, so any methods that reference them will take a CName value



[1]: https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function#FNV-1a_hash


## Mathematical Types

| Keyword       | Type               | Components                                              |
|---------------|--------------------|---------------------------------------------------------|
| `Vector2`     | 2-Component Vector | `X: float`<br/>`Y: float`                               |
| `Vector3`     | 3-Component Vector | `X: float`<br/>`Y: float`<br/>`Z: float`                |
| `Vector4`     | 4-Component Vector | `X: float`<br/>`Y: float`<br/>`Z: float`<br/>`W: float` |
| `Quaternion`  | 4D Complex Number  | `i: float`<br/>`j: float`<br/>`k: float`<br/>`r: float` |
| `EulerAngles` | 3 Rotational Axes  | `Roll: float`<br/>`Pitch: float`<br/>`Yaw: float`       |
| `Transform`   | Composite of `Vector4` and `Quaternion` | `position: Vector4`<br/>`orientation: Quaternion`       |
| `Matrix`      | 4x4 Matrix composed of 4 `Vector4`'s | `X: Vector4`<br/>`Y: Vector4`<br/>`Z: Vector4`<br/>`W: Vector4` |
