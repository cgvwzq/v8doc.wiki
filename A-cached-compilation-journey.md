The browser can execute Javascript code in several ways (javascript: pseudo-URI, events, eval...), by now we will focus on the most common case when an HTML page has a `script` element.

There are 4 different parts of the code taking place in this process:

* HTML Parser (Chromium)
* DOM (Chromium)
* Bindings (from Chromium to V8)
* V8

**add graphic **

In order take a global picture of this process I have tried to follow the execution path by reading the Chromium and V8 source code, what can be a litle painful if you are browsing the source via web. _Eclipse CDT_ helps a lot.

#### HTMLScriptRunner::runScript(Element *script, ...)
https://chromium.googlesource.com/chromium/blink/+/master/Source/core/html/parser/HTMLScriptRunner.cpp

When the parser finds an `script` element it basically creates 2 objects: a `ScriptLoader` which stores the line number, character encoding, wether its an external script or not and a reference to `ScriptResource` which inherits `ResourceClient` and among other things will hold cached data; and `ScriptSourceCode` which stores the source, the `KURL` of the loaded resource, line/column where source starts and more.

After that, depending on the type of script, the `ScriptLoader`'s `executeScript` method will be invoked.

#### ScriptLoader::executeScript(ScriptSourceCode sourceCode, ...)
https://chromium.googlesource.com/chromium/blink/+/master/Source/core/dom/ScriptLoader.cpp

This method identify the context of execution (`document`), performs some security checks according CSP (Content-Security-Policy), based on this defines the `AccessControlStatus` and invokes the binding classes to go to the V8 world.

`frame->script()->executeScriptInMainWorld(sourceCode, accessControlStatus, ...)`

#### ScriptController::executeScriptInMainWorld(...)
https://chromium.googlesource.com/chromium/blink/+/master/Source/bindings/core/v8/ScriptController.cpp

From this point things start to happen. We can skip a couple of function calls...

`evaluateScriptInMainWorld(...` and `executeScriptAndReturnvalue(...)`

In the last one the `V8CacheOptions` flag is set to default (which means "code cache") and then the compilations starts invoking a `V8ScriptRunner::compileScript()` that returns an `Script` object that will be passed to another method for execution. Let's focus on the compilation.

#### V8ScriptRunner::compileScript(ScriptSourceCode source, v8::Isolate isolate, AccessControlStatus access, V8CacheOptions cacheOptions)
https://chromium.googlesource.com/chromium/blink/+/master/Source/bindings/core/v8/V8ScriptRunner.cpp

Checks the source file does not exceed the maximum `V8::String:kMaxLength`. Creates the `v8::ScriptOrigin` and executes the `selectCompileFunction` which will trigger one mode compilation or other based on the `CachedMetaData` of the `resource`. Here we also find an split depending if the script is "streamed"[*](http://blog.chromium.org/2015/03/new-javascript-techniques-for-rapid.html) or not (the first one means that will start compilation before downloading the whole file).

If the `resource` was cached we will invoke `compileAndConsumeCache`, otherwise it will be `compileWithoutOptions` (does not use cache) or `compileAndProduceCache` what will compile the source and `put` it in the cache.

Following the `compileAndCOnsume` path, a `V8::ScriptCompiler::Source` is created with the source code, the origin object and the cached data, and a jump to the real V8 engine is performed via `V8::ScriptCompiler:Compile(isolate->currentContext(), v8::ScriptCompiler:Source &source, kConsumeCodeCache)`.

#### ScriptCompiler::Compile(Local<Context> context, Source *source, CopmileOptions compileOptions)
https://chromium.googlesource.com/external/v8/+/master/src/api.cc

This method will call `CompileUboundInternal` what basically creates a `SharedFunctionInfo`. In order to do this another call is done to `Compiler::CompileScript`.

#### Compiler::CompileScript(...)
https://chromium.googlesource.com/external/v8/+/master/src/compiler.cc

This method has a lot of parameters, which basically are properties of the objects create along the way (source code, resource name, line and column offsets, cached data, options...).

The first thing done is to reference the `CompilationCache` associated to the current `isolate`. Each isolate will use an independent compilation cache.

The algorithm for a hit/miss is the following:

```
Lookup in compilation cache if not an extension

if miss then
   check embedder's cache // the MetaDataCacheHandler seen above
   if hit then
      promote to per-isolation compilation cache
      return script
   else
      fallback to compilation
else
   return script
```

And now we have the unoptimized native code for that script. Note that we have only followed one path flow, and not too deeply, but hopefully will be a good starting point.

## References
* https://developers.google.com/v8/embed
* https://chromium.googlesource.com/v8/v8.git
* https://chromium.googlesource.com/chromium/blink
* [Compilation code cache design doc](https://docs.google.com/document/d/1HY4jVB3mCoYWADaZgmRxFmC2vm8qFKUzdC4NZN5oVZA/view#heading=h.ijtb4m8g3w00)