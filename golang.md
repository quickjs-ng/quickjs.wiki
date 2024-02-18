Calling QuickJS functions from [cgo](https://pkg.go.dev/cmd/cgo) requires:

1. Pinning the goroutine to the OS thread with `runtime.LockOSThread()`, or

2. Disabling the stack overflow check with `C.JS_SetMaxStackSize(rt, 0)`

Otherwise `InternalError: stack overflow` exceptions manifest when the Go runtime moves the goroutine to another OS thread.

The first option is likely the safest.

<hr>

Callbacks to Go functions can be implemented as follows:
```go
package main

//#cgo LDFLAGS: -lquickjs -lm
//#include "quickjs.h"
//#include <stdlib.h> // free()
//JSValue foo(JSContext *cx, JSValue thisObj, int argc, JSValue *argv);
import "C"

import (
        "runtime"
        "unsafe"
)

func main() {
        rt := C.JS_NewRuntime()
        defer C.JS_FreeRuntime(rt)
        cx := C.JS_NewContext(rt)
        defer C.JS_FreeContext(cx)
        global := C.JS_GetGlobalObject(cx)
        defer C.JS_FreeValue(cx, global)
        name := C.CString("foo")
        defer C.free(unsafe.Pointer(name))
        fun := (*C.JSCFunction)(C.foo)
        val := C.JS_NewCFunction2(cx, fun, name, /*length*/1, C.JS_CFUNC_generic, /*magic*/0)
        // note: JS_DefinePropertyValueStr() takes ownership of |val| - don't call JS_FreeValue()
        C.JS_DefinePropertyValueStr(cx, global, name, val, C.JS_PROP_CWE)
        // ...
}

//export foo
func foo(cx *C.JSContext, thisObj C.JSValue, argc C.int, argv *C.JSValue) C.JSValue {
        args := unsafe.Slice(argv, int(argc))
        // ...
}
```