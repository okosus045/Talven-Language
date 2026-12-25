# Talven 5.0.0 — Syntax reference

[Русский](SYNTAX.ru.md) · [README](README.md)

## Program, values and functions

```tvn
fn square(x:Int):Int = x*x;
fn main():Int {
    let n=5;             // immutable binding
    var total:Int=0;     // mutable binding
    for i in n { total+=square(i); }
    println(total);      // 30
    return 0;
}
```

`fn` is optional, `keep` aliases `let`, `change` aliases `var`, `give` aliases `return`. Return types use `:`, `->` or `=>`. Semicolons end statements; braces delimit blocks. Use `//` or `/* ... */` comments. `const` is a local scalar literal. Function defaults must be trailing scalar literals of the declared type.

| Type | Meaning |
| --- | --- |
| `Int` | Signed 64-bit, checked overflow |
| `Float`, `Double` | Finite IEEE-754 binary64, explicit conversions |
| `Bool` | `true` or `false` |
| `String` | Immutable byte string; UTF-8 literals |
| `Unit` | No returned value |
| `ByteBuffer` | Mutable bytes 0–255, up to 16 MiB |
| `IntBuffer` | Mutable Int64 array, up to 1,000,000 items |
| `FloatBuffer` | Mutable finite Float64 array, up to 1,000,000 items |
| `Task` | Opaque task handle |

Int operators: `+ - * / %`; Float: `+ - * /`. Unary `-`, equality/ordering comparisons, `&& || !` (`and or not`), and compound assignment are supported. Integer division truncates toward zero; overflow, division by zero, and nonfinite Float values are errors. Convert explicitly with `int_to_float` and `float_to_int`. Binary64 is not exact decimal arithmetic.

## Control flow and records

```tvn
struct Point { x:Float, y:Float, visible:Bool }
alias Count=Int;
fn total(n:Count=4):Int {
    var s=0;
    for i in 1..=n { if i==2 {continue;} s+=i; }
    return s;
}
fn main():Int {
    var p=Point(3.0,4.0,true);
    p.x+=1.0;
    match total() {
        case 8 {println("eight");}
        else {println("other");}
    }
    while p.visible {p.visible=false;}
    return 0;
}
```

`for i in n` and `for i in 0..n` enumerate `0` to `n-1`; `..=` includes the end. `break` and `continue` work in loops. Match evaluates the value once, tests equal scalar cases in order, and has optional `else`; no fallthrough. Records have 1–4 scalar `Int`, `Bool` or `Float` fields; positional constructors and value-copy semantics. Nested/managed record fields and record arrays are not yet supported. `type` is another alias keyword.

## Strings, buffers and files

```tvn
fn main():Int {
    let text="Name: Talven";
    let i=string_find(text,"Talven");
    println(string_slice(text,i,6));
    let nums=[1,2,3];
    nums[1]+=10;
    let bytes:ByteBuffer=[0,255];
    let floats=[1.0,2.5];
    var empty:IntBuffer=[];
    for item in nums {println(item);}
    file_write("data.bin",bytes);
    println(buffer_length(file_read("data.bin")));
    return 0;
}
```

String APIs: `len`, `string_byte_length`, `string_byte_at`, `int_to_string`, `string_find`, `string_slice`, concatenation `+`. Length/indexing and slices are byte-based, not Unicode code points. Find returns `-1` for no match, `0` for an empty needle. Strings up to 16 MiB use shared immutable storage.

Buffers share mutable storage on assignment; `let` prevents rebinding, not mutation. Indices start at zero and are checked. Foreach snapshots the initial length; resizing smaller while iterating may trap.

- Byte: `buffer_new`, `buffer_push`, `buffer_length`, `buffer_get`, `buffer_set`, `buffer_clear`, `buffer_count`, `buffer_append_string`, `buffer_from_string`, `buffer_to_string`.
- Int: `int_buffer_new`, `int_buffer_filled(count,value)`, `int_buffer_push`, `int_buffer_length`, `int_buffer_get`, `int_buffer_set`, `int_buffer_pop`, `int_buffer_clear`, `int_buffer_fill`, `int_buffer_add_scalar`, `int_buffer_sum`, `int_buffer_dot`.
- Float: `float_buffer_new`, `float_buffer_filled(count,value)`, `float_buffer_push`, `float_buffer_length`, `float_buffer_get`, `float_buffer_set`, `float_buffer_pop`, `float_buffer_clear`, `float_buffer_fill`, `float_buffer_sum`, `float_buffer_dot`, `float_buffer_scale`, `float_buffer_add_scalar`.

Bulk sums/dots check every running result and product; dot inputs must have equal lengths. Scalar bulk mutations validate before writing. File APIs: `file_read`, `file_write`, `file_read_text`, `file_write_text`. File contents are bytes (no newline/encoding conversion); paths use UTF-8 and normal Windows access permissions. Limit 16 MiB. Writes truncate the target and are not atomic.

## Networking, timing and parallelism

```tvn
fn compute(n:Int):Int {
    var result=0;
    for i in n {result+=i;}
    return result;
}
fn main():Int {
    let a=spawn(compute(10000));
    let b=spawn(compute(5000));
    println(join(a)+join(b));
    // Explicit network request; returns body for 2xx.
    // println(http_get("https://example.com"));
    return 0;
}
```

`http_get(url)` and `http_post(url,json)` support HTTP/HTTPS using Windows WinHTTP, system TLS trust, up to 8 MiB request/response, no automatic cookies, redirects, authorization or proxies. Non-2xx is an error. The runtime has timeouts and a bounded read deadline. These calls are not a full HTTP server or asynchronous network stack.

`print`, `println`, `say`, `sayline`, `abs`, `min`, `max`, `math_sign`, `math_clamp`, `random`, `clock_ms`, `clock_us`, `thread_id`, `sleep_ms` are available where the backend permits. Elapsed clocks are monotonic, not wall-clock timestamps.

Native `spawn`/`join`: up to four scalar arguments and an Int result; four reusable worker threads, 64 queued tasks and 4,096 live handles. Worker graphs cannot use shared mutable buffers, strings, networking, file I/O, FFI, timers, nested tasks or printing. Handle ownership is automatic; normal exit drains the queue. GPU: `gpu_available()` and `gpu_vector_add(a,b)` use OpenCL in the VM if supported by the driver; not automatic GPU offload. SIMD: `simd_dot4_i16`, `simd_dot8_i16` validate signed 16-bit lanes.

## Modules

`math.tvn`:
```tvn
pub fn twice(x:Int):Int {return x*2;}
```

`main.tvn`:
```tvn
import "math.tvn" as math;
fn main():Int {println(math.twice(7));return 0;}
```

Imports are explicit local `.tvn` paths and must remain inside the entry directory. Aliases qualify public functions/records; private names remain local. No automatic network dependency resolution. Bytecode readers accept formats 13–23; the newest emitted format depends on used features.

## Native libraries and FFI

`library.tvn` (no `main` needed):

```tvn
fn count_bytes(data:ByteBuffer,value:Int):Int {return buffer_count(data,value);}
fn score(base:Int, bonus:Int):Int {return base+bonus*3;}
```

```powershell
talven dll library.tvn -o extension.dll
```

Generated C header/import library are beside the DLL. C ABI exports `talven_fn_name`. Scalar mapping: Int=`int64_t`, Bool=`uint32_t` (0/1), Float=`double`, Unit=status only. Out parameters are written only after success. Status: 0 OK, 1 invalid argument, 2 overflow/nonfinite result, 3 divide by zero, 4 depth limit. Callers must provide valid aligned output storage.

**Borrowed spans:** `ByteBuffer`=`const uint8_t*` + `uint64_t count`; `IntBuffer`=`const int64_t*` + count; `FloatBuffer`=`const double*` + count. Length is elements. Caller owns readable stable memory for the call, null only with zero count, aligned 64-bit inputs. DLL can read lengths and indices, use count/sum/dot and loops, not mutate, resize, return or retain buffers. No copying or heap allocation for input. Size limits above. Scalar ABI v1 stays compatible; span-aware library exports `talven_span_abi_version() == 1`. Mixed DLL calls use a checked bounded stack (120 local/operand slots); scalar-only uses 256. Up to 32 parameters, depth 64.

C++:
```cpp
#include "extension.h"
int64_t output=0;
int32_t status=talven_fn_count_bytes(data,length,42,&output);
```

For local DLL calls from Talven:

```tvn
extern fn score(base:Int,bonus:Int):Int from "extension.dll";
fn main():Int {println(score(100,15));return 0;}
```

Inbound `extern fn` remains restricted to 0–4 scalar arguments and scalar/Unit results; the runtime validates version and typed signature markers. DLL paths are local relative to the runtime artifact. Use only trusted DLLs; they execute native code, not in a sandbox. Borrowed spans are for C-compatible host calls, not arbitrary DLL signatures. Native modules require integration at the source/build level, not injection into a running unrelated app.

## Command-line tools

```powershell
talven check main.tvn
talven run main.tvn
talven build main.tvn -o main.tvc
talven asm main.tvn -O3 -o main.asm
talven native main.tvn -O3 -o main.exe
talven dll-check library.tvn
talven dll library.tvn -o extension.dll
talven doctor
talven -version
```

Optimization levels O0–O4 (default O2); `-Ofast` is an alias for O4 and does not remove checked arithmetic/TLS guarantees. O4 uses SSA where supported. Native and VM semantics are checked; unsupported native operations return diagnostics. Talven 5.0.0 does not yet include a tracing GC, generics, classes, an unrestricted async runtime or a full package ecosystem.
