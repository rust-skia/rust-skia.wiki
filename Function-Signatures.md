# Function Signature Conventions

Following are recommendations for modeling function signatures.

## Grouping

Every function _should_ group parameters that belong together. Either by expecting a more abstract type that implements an appropriate `From<T>` for the more generic type, or if none is available, by expecting a tuple.

For example, instead of:

```rust
pub fn scale(&mut self, sx: f32, sy: f32);
```

expect a tuple:

```,
pub fn scale(&mut self, (sx, sy): (f32, f32));
```

And instead of:

```rust
pub fn translate(&mut self, dx: f32, dy: f32);
```

use the more abstract type:

```rust
pub fn translate(&mut self, delta: Vector);
```

## Options & Defaults

### Prefer `Option<T>` over `T::default()`

In general, the need of passing `T::default()` _should_ not be required when a function is called, even if the default value is obvious and the best choice.

The rationale is that to deciding if a default value is the correct one requires more cognitive resources than _not_ specifing a value at all. Rust does not support optional parameters, but an `Option<T>` type. So instead of expecting _a_ value and assuming that the developer gets it to pass `T::default()` or `Default::default()`, a function _should_ expect the `Option<T>` type instead.

So instead of:

```rust
pub fn scale(&mut self, (sx, sy): (f32, f32), pivot: Point);
```

expect `Option<Point>` even though `Point::default()` is the reasonable default.

```rust
pub fn scale(&mut self, (sx, sy): (f32, f32), pivot: Option<Point>);
```

## Impl Traits

### `impl Into<T>`

Every function that takes a simple type, for which reasonable `From` traits are implemented, _should_ accept it via the `Into<T>` trait.

So instead of `point: Point`, for which`From<(f32, f32)>` exists, prefer `point: impl Into<Point>` instead.

### `impl AsRef<T>`

Every function that takes a wrapper `Handle<T>` or `RCHandle<T>` should be accept it via the `AsRef<T>` trait.

Note that for these types, the trait `AsRef<T>` _must_ be implemented for `T`.

### `impl Into<Option<T>>`

For every function that takes a simple type wrapped in an `Option<T>`, for which _no_ `From` trait's are implemented or are not used usually, it's recommended to use `impl Into<Option<T>>` instead of `Option<T>`. This change supports an implicit conversion from a value into `Some(value)`, so that for a function `fn test(value: impl Into<Option<usize>>)` the following invocations are possible:

- `test(100)`
- `test(Some(100))`
- `test(None)`

### Signature Upgrades

This section attempts to collect implications and recommendations for the upgrade path from one signature to another.

#### Support passing `value` instead of `Some(value) ` when the function expects an `Option<T>`

This can be done by changing a `Option<T>` to an `impl Into<Option<T>>`:

- Recommended if T is a simple type passed by value.

- May be applied if T is a const reference and also used mostly as a const reference in client code. Note that this change requires an additional lifetime to be added to the function's signature.
  
- Not recommended if T is a const reference but usually used in client code as a mutable one:
  Example which worked before:

  ```rust
  let paint = &mut Paint::default();
  my_fn(Some(paint)); // converts mutable reference to &Paint.
  ```

  will lead to an compilation error after the change.

This may break client invocations if they rely on the type inferencer for figuring out the type. For example, passing `Default::default()` _will_ result in an compilation error after the change. Assuming that `Default::default()` is an anti-patern anyways, passing `None` should be the preferred option here.

