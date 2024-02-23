## Wrapper Types

In Rust, wrapper types are used to encapsulate C++ types. This page attempts to explain them.

#### Interfacing

In general and for all wrapper types, the C++ object can be accessed by the `.native()` or `.native_mut() `functions that return a reference to the native object. These functions are mostly used to invoke the [bindgen](https://github.com/rust-lang/rust-bindgen) generated C++ methods.

#### Send & Sync

The strategy for deciding if Send & Sync are implemented:

- `RCHandle<>`:
  - Default: not Send nor Sync but `clone()` is supported and reference counted types can be sent between threads when their reference counter is 1 with 
a `Sendable<>` wrapper type.
  - Send & Sync may be implemented if either
    - The type is immutable.
    - The type is explicitly stated as thread safe in the Skia documentation.
- `Handle<>`,  `RefHandle<>`:
  - Default: not Send nor Sync
  - Send & Sync may always be implemented except
    - if the type refers to other types.
    - if there is some kind of "unprotected" interior mutability involved (volatile fields, caches that are modified without a mutex, etc.).
    - if the type is not meant to be shared (this is somewhat subjective).

### `RCHandle<T>`

A wrapper type that is used to for a reference counted type. Internally, it is represented by a pointer only.

`RCHandle` _requires_ the trait `NativeRefCounted` to be implemented on the native type. If the reference counter is managed by the base class `SkRefCntBase`, the simpler trait `NativeRefCountedBase` _must_ be implemented instead.

`RCHandle` based types support single threaded shared mutability, its `clone()` function copies the native pointer and increases the reference count of the native object it refers to. Its `drop()` function decreases the reference count.

#### Declaration

By referring to a reference counted base class:

```rust
pub type Image = RCHandle<SkImage>;

impl NativeRefCountedBase for SkImage {
    type Base = SkRefCntBase;
}

impl RCHandle<SkImage> {
    ...
}
```

With a custom set of reference counter access functions:

```rust
pub type Data = RCHandle<SkData>;

impl NativeRefCounted for SkData {
    fn _ref(&self) {
        unsafe { C_SkData_ref(self) }
    }

    fn _unref(&self) {
        unsafe { C_SkData_unref(self) }
    }
}

impl RCHandle<SkData> {
    ...
}
```

#### Interfacing

As a general rule, when reference counted values are transferred between C++ and Rust code, the responsibility to _increase_ the reference counter for the purpose of sharing belongs to the sender's side. 

So for the C++ to Rust transfer:

- If the reference counted object is referred to by a bare pointer, the reference count of a non-null pointer is increased before passing it to Rust. If that C++ function is called from the Rust side, the reference counter is increased before passing it to C++.

  For example:

  ```rust
  pub fn typeface(&self) -> Typeface {
      Typeface::from_unshared_ptr(unsafe {
          self.native().getTypeface()
      }).unwrap()
  }
  ```

- If the reference counted object is wrapped with a smart pointer, the reference count isn't changed and the pointer is unwrapped with a `.release()` call before returning it to Rust.
  Note that returning C++ smart pointer types to Rust is not possible by returning them from a "C" function because of the calling convention, so a C function to unwrap the pointer needs to be defined.
For example:
  
  ```C++
  extern "C" SkImage* C_SkImage_MakeFromBitmap(const SkBitmap* bitmap) {
      return SkImage::MakeFromBitmap(*bitmap).release();
  }
  ```
  
and called from Rust:
  
  ```rust
  Image::from_ptr(unsafe {
      C_SkImage_MakeFromBitmap(bitmap.native())
  })
  ```

And for the Rust to C++ case:

- If the C++ code expects a bare pointer, it's _probably_ safe to assume that the C++ function uses the object temporarily only, and so the reference counter does not need to be increased before passing it.

  > Note: sometimes, to be sure, a look into the implementation is needed.
- If the C++ code expects a smart poiner, the reference counter must be increased on the Rust side before the pointer is passed. On the C++ side, the pointer is wrapped into a smartpointer without increasing its reference count.

### `Handle<T>`

This wrapper is the one most frequently used and wraps an _in memory_ version of a C++ type. It is used for all types that have the following properties:

- they are not reference counted

- they _can not_ be copied by a `memcpy()` in C++

- they don't have interior pointers

  >  This is because Rust may move objects around in memory.

- they only get referred to by other objects through Rust's ownership model or borrow checking rules

  > It's not supported that another C++ object points to the wrapped object persistently without Rust knowing about. This is another consequence of Rust moving objects around freely.

- the binding generator was able to generate a correct layout

`Handle` _requires_ the trait `NativeDrop` to implemented on the native type so that it knows how to destruct an object when it goes out of scope.

Optionally, the traits `NativeClone`, `NativePartialEq`, and `NativeHash` may be implemented for the native type to derive the Rust traits `Clone`, `PartialEq`, and `Hash` for the wrapper type.

#### Declaration

With `NativeDrop`, `NativeClone`, and `NativePartialEq`:

```rust
pub type Path = Handle<SkPath>;

impl NativeDrop for SkPath {
    fn drop(&mut self) {
        unsafe { C_SkPath_destruct(self) }
    }
}

impl NativeClone for SkPath {
    fn clone(&self) -> Self {
        unsafe { SkPath::new1(self) }
    }
}

impl NativePartialEq for SkPath {
    fn eq(&self, rhs: &Self) -> bool {
        unsafe { C_SkPath_Equals(self, rhs) }
    }
}

impl Handle<SkPath> {
    ...
}
```

### `RefHandle<T>`

This wrapper is used for C++ types that are stored on the heap exclusively:

```rust
type Paragraph = RefHandle<SkParagraph>;

impl NativeDrop for SkParagraph {
    fn drop(&mut self) {
        unsafe { C_SkParagraph_delete(self) }
    }
}
```

`RefHandle<T>` also requires a `NativeDrop` implementation, but in contrast to `Handle<T>`, must invoke a function that destructs the object _and_ frees its memory.

In C++, heap objects are usually wrapped with a `unque_ptr<T>` .

