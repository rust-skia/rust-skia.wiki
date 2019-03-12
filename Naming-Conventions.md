# Naming Conventions

This page defines naming convention that should be used to create interfacing code.

## C Interfacing Functions

The `extern "C"` functions that are needed to interface with C++ binding functions that cannot be properly accessed from Rust (for example when they return a smart pointer) should begin with the prefix`C_`, this way we can whitelist them all with one match pattern `C_.*` in the bindgen builder configuration. 

The function name should include the class / struct name they are interfacing with and then the method's name. Name parts are separated by `_`, static methods begin with an uppercase letter, member methods with a lower case letter.

For example:

```C++
extern "C" SkImage* C_SkSurface_makeImageSnapshot(SkSurface* self) {
    return self->makeImageSnapshot().release();
}
```

## Rust Types and Functions

We would like to avoid any abbrevations that are appearing in struct names, like `Sk` or similar. For the skia binding of `SkSurface`, for example, we prefer to use the name `skia::Surface`. A `GrContext`should be named `GraphicsContext` or `graphics::Context`.

Static "constructor" functions that begin in Skia with `Make` should be named in Rust with `new_` or `from_` depending on context. Abbrevations that indicate function parameter variants may be used (`Rect::new_iwh()`, (i)int (w)idth (h)eight for example) . In general, the naming should be *very similar* to the original API but when possible be Rust idiomatic, so that a Rust developer can use the original Skia documentation without much mental translation.

