# Simple Types

Simple types are small types, that are copyable and do do have value semantics. They are in general layouted as closely to their original C++ type as possible. Examples are `Point`, `Rect`, but also `Matrix` and `RRect` (a rect with rounded corners) and all enum types and bitflags types.

If the type can be represented as a bit-for-bit in Rust, it should be marked as

`NativeTransmutable<[CppType]> for [RustType] {}`, 

which provides functions that can be used to access instances of the C++ / Rust type without copying it.

## Conversions

Simple Types that can be converted _unambiguously_ from a more generic type (like a tuple) or from a type that represents a subset of values, should support a `From<>` trait for that _simpler_ type. 

A simpler type _must_ be converted with a [total _and_ injective](https://en.wikipedia.org/wiki/Partial_function) function (meaning that the conversion function is never allowed to fail and converts _all_ input values to _distinct_ output values).

## Functions that take Simple Types

Simple Types that are recommended by [clippy](https://github.com/rust-lang/rust-clippy) to be passed by value and so are _cheap_ to copy (usually with no more than three primitive types), _must_ be passed as value. Examples are `Point`, `Size`.

Functions accepting simple types that are passed by value _should_ be generic and accept the type as `Into<T>` trait.

Simple Types that are recommended to be passed by reference, _must_ be passed as reference. Examples are `Rect`, `RRect`.

Functions accepting simple types that are passed by reference _should_ be generic and accept the type as a `AsRef<T>` trait.

## Simple Enum Types

Enum types and their variant names are usually rewritten in the binding generator in  `build_support/skia.rs` and re-exported from skia-safe:

```rust
pub use skia_bindings::BlendMode as BlendMode;
```

To verify that the binding generator properly rewrites the variant names, a small test case should be added, like:

```rust
#[test]
fn test_blend_mode_naming() {
    let _ = BlendMode::SrcOver;
}
```

If rewriting is not possible, an enum type can be mirrored in Rust with the following attributes:

```rust
#[derive(Copy, Clone, PartialEq, Eq, Debug, Hash)]
#[repr(RT)]
```

Where `RT` is the representation integer type, currently this is either `u8` or `i32`.

The enum itself is declared like a regular Rust Enum:

```rust
pub enum ClipOp {
    Difference = SkClipOp::kDifference as _,
    Intersect = SkClipOp::kIntersect as _
}
```

In addition to that, the `NativeTransmutable` trait needs to be implemented and a small test function to prove that the representation type matches in size:

```rust
impl NativeTransmutable<SkClipOp> for ClipOp {}
#[test] 
fn test_clip_op_layout() { 
    ClipOp::test_layout() 
}
```

To convert from a C++ enum the function `from_native()` is used, to convert to a C++ enum, use `into_native()`. 

Currently, these conversion function don't verify if the C++ enum values are valid Rust values, so to be on the safe side, the Rust side has to be updated to match the Skia library when enum values are added.

References can be converted without copying by `native()` and `native_mut()`, which also works for arrays and slices.

## Native Enum Types

For certain Enum types, it's possible to reexport them from the generated bindings:

```Rust
pub use skia_bindings::skia_textlayout_RectHeightStyle as RectHeightStyle;
```

> Note: I would rather prefer to use a type alias here, but that would break the variant name completion in CLion.

Things to consider before reexporting Enum types:

- Enum variant names don't have prefixes or suffixes in Rust, so the bindgen generator needs to be configured to rename them.
- If the type needs to implement the `Default` trait, it has to be done in the skia-bindings package.

## Simple Value Types

Value types are defined in Rust as [newtypes](https://doc.rust-lang.org/rust-by-example/generics/new_types.html) with the following attributes:

```rust
#[derive(Copy, Clone)]
#[repr(transparent)]
```

Depending on the type, `PartialEq`, `Eq`, `Default`, `Debug` may be derived. The value type is declared as a newtype and must implement the `NativeTransmutable` trait, for example:

```rust
struct Matrix(SkMatrix);

impl NativeTransmutable<SkMatrix> for Matrix {}

#[test] fn test_matrix_layout() {
    Matrix::test_layout() 
}
```

Like enum types, values can be converted from and to C++ with `from_native()` and `into_native()`. And references can be converted to native references or pointers with `native()` and `native_mut()`.

## Bitflag Types

are defined by using the `bitflags!` macro from the [bitflags crate](https://docs.rs/bitflags/1.0.4/bitflags/).

For example:

```rust
bitflags! {
    pub struct PathSegmentMask: u32 {
        const LINE = SkPath_SegmentMask::kLine_SegmentMask as _;
        const QUAD = SkPath_SegmentMask::kQuad_SegmentMask as _;
        const CONIC = SkPath_SegmentMask::kConic_SegmentMask as _;
        const CUBIC = SkPath_SegmentMask::kCubic_SegmentMask as _;
    }
}
```

To convert from a C++ bitflag enum to Rust, the function `from_bits_truncate` _must_ be used, to strip off invalid bits in the conversion to the Rust value.

To convert a Rust bitflag enum to C++, the function `bits` _should_ be used.

