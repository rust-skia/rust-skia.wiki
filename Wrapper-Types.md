## Wrapper Types

When we started to create the bindings, we needed to create a number of different wrapper types. This page attempts to explain them starting with the most complex one.

#### Interfacing

In general, and for all handle types, the native instance of the handle can be accessed by calling `.native()` or `.native_mut()`, which returns a reference to instance's type. These two functions are usually used to call into other bindgen generated C++ functions by implicitly converting the reference into a pointer.

### `RCHandle<T>`

A wrapper type that is used to for a reference counted type. It is internally represented by a pointer only.

`RCHandle` _requires_ the trait `NativeRefCounted` to be implemented on the native type. If the reference counter is managed by the base class `SkRefCntBase`, the simpler trait `NativeRefCountedBase` _must_ be implemented instead.

At the time of this writing, `RCHandle` based type support single threaded shared mutability, its `clone()` makes a copy of the handle and its pointer and increases the reference count. Its `drop()` function decreases the reference count.

#### Declaration

By referring to a reference counted base class:

```rust
pub type Image = RCHandle<SkImage>;

impl NativeRefCountedBase for SkImage {
    type Base = SkRefCntBase;
    fn ref_counted_base(&self) -> &Self::Base {
        &self._base._base
    }
}

impl RCHandle<SkImage> {
    ...
}
```

With a custom set of counting functions:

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

As a general rule, when we transfer reference counted values between C++ and Rust code, the responsibility to _increase_ the reference counter for sharing, is at the sender side. 

So for the C++ to Rust transfer:

- If the ref counted instance is represented as a bare pointer, the reference count of a non-null pointer is increased before returning it to Rust. If that C++ function is called directly from the Rust side, then the reference counter is increased there.
  For example:

  ```rust
  pub fn typeface(&self) -> Typeface {
      Typeface::from_unshared_ptr(unsafe {
          self.native().getTypeface()
      }).unwrap()
  }
  ```

- If the reference counted instance is wrapped in a smart pointer, the reference count isn't changed and the pointer is unwrapped with a `.release()` call before returning it to Rust.
  Note that returning C++ smart pointer types to Rust is not possible by returning it from a "C" function because of the calling convention, so a C function to unwrap the pointer needs to be defined, for example:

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

- If the C++ code expects a bare pointer, it's probably safe to assume that the C++ function uses the instance temporarily only, and so the reference counter does not need to be increased before passing it.
- If the C++ code expects a smart poiner, we'd increase the reference counter on the Rust side and then pass the pointer. On the C++ side, the pointer is wrapped into a smartpointer without increasing its reference count.

### `Handle<T>`

This wrapper is the one used mostly and wraps an _in memory_ version of a C++ type. It is used for all non-reference counted types that _can not_ be copied by a `memcpy()` but for which the binding generator was able to generate a correct layout.

`Handle` _requires_ the trait `NativeDrop` to implemented on the native's type, so that it knows how to destruct an instance when it goes out of scope.

Optionally, the traits `NativeClone`, `NativePartialEq`, and `NativeHash` can be implemented to implicitly support the Rust traits `Clone`, `PartialEq`, and `Hash` for the wrapper type.

#### Declaration

With `NativeDrop`, `NativeClone` and `NativePartialEq`:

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

### `ValueHandle<T>`

`ValueHandle` is used for all types can can be safely copied in memory and bindgen generated the correct layout for. It requires the `Clone` trait to be already existing for the wrapped type. 

To implement `PartialEq`, the trait `NativePartialEq` must be implemented for the native type.

Note, `ValueHandle` is in review right now and may be removed in the future.

 