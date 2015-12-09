# V8 main concepts
V8 is the Javascript engine used by Chromium unlike Chakra (IE's JScript interpreter), SpiderMonkey (Firefox's one) or JavaScriptCore (aka Nitro, for Safari). V8 is a Javascript virtual machine using JIT compilation to produce native code.

Right now, there are several compilers:

* `full-codegen` is the full compiler and produces quick and unoptimized native code.
* `CrankShaft` optimizer for "hot" functions (being replaced by `TurboFan`).
* `Ignition`, an interpreter that executes a low-level bytecode for "cold" functions. [more](https://docs.google.com/document/d/11T2CRex9hXxoJwbYqVQ32yIPMh0uouUZLdyrtmMoL44/edit?pli=1)

V8's runtime use a profiler to remember which functions are executed frequently ("hot") and a "type" feedback in order to predict which type of Object is usually used. This allows to use ICs (Inline Caches) to improve efficiency on the fly. Hot functions will be passed to the optimizer compiler, which is slower.

### Source code elements

#### v8::Isolate - [source](https://chromium.googlesource.com/v8/v8.git/+/master/src/isolate.h)
Independent copy of the VM with its own heap. The `embedder` (application using V8, such as Chrome) can create multiple isolates and use them in parallel in multiple threads. An isolate can be entered by at most one thread at any given time.

#### v8::Context - [source](https://chromium.googlesource.com/v8/v8.git/+/master/src/contexts.h)
Execution environment that allows separate and unrelated Javascript applications to run in a single instance of V8. You must explicitly specify the `context` where a Javascript code will run.
Creating a new `context` is expensive, but with V8's `snapshot=yes` feature, the time will be optimized since the snapshot includes a serialized heap with compiled code for the built-in Javascript code.
In V8 a SOP "origin" is defined as a context. In order to access a context other than the one from which you are calling, you need to use security tokens or security callbacks (checks name of property being accessed and type of access: read, write or delete). In Google Chrome a special callback is used to allow access only to: `window.focus()`, `window.blur()`, `window.close()`, `window.location`, `window.open()`, `history.forward()`, `history.bacl()`, and `history.go()`.

#### v8::Handle - [source](https://chromium.googlesource.com/v8/v8.git/+/master/src/handles.h)
Javascript `Object`'s reference in the heap managed by the v8 GC (Garbage Collector). There are several types of handles:

* `Local` handles are held on a stack. Its lifetime is determined by a handle scope, which is often created at the beginning of a function call. Local handles have the class `Local<SomeType>`.
* `Persistent` handles provide a reference to a heap-allocated Javascript Object. Lifetime longer than a function call.
* `Eternal` and `PersistentValueMap` or `PersistenValueVector`.

A handle scope is a container that holds lots of handles. When the handle `Scope`'s destructor is called all handles created within that scopes are removed from the stack.

## References
* https://developers.google.com/v8/embed
* https://chromium.googlesource.com/v8/v8.git