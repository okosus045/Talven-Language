# Talven 5.0.0 — справочник синтаксиса

[English](SYNTAX.md) · [README](README.ru.md)

## Программы, значения, функции

```tvn
fn square(x:Int):Int = x*x;
fn main():Int {
    let n=5;             // неизменяемая переменная
    var total:Int=0;     // изменяемая переменная
    for i in n { total+=square(i); }
    println(total);      // 30
    return 0;
}
```

`fn` необязателен. `keep` равнозначен `let`, `change` — `var`, `give` — `return`. Тип результата задаётся через `:`, `->` или `=>`. Операторы заканчиваются точкой с запятой; блоки ограничены фигурными скобками. Комментарии `//` и `/* ... */`. `const` — локальный константный литерал. Параметры по умолчанию задаются в конце списка скалярными литералами нужного типа.

| Тип | Назначение |
| --- | --- |
| `Int` | Знаковое 64-битное целое с проверкой переполнения |
| `Float`, `Double` | Конечное число IEEE-754 binary64, явные преобразования |
| `Bool` | `true` или `false` |
| `String` | Неизменяемая последовательность байтов; литералы UTF-8 |
| `Unit` | Нет возвращаемого значения |
| `ByteBuffer` | Изменяемый массив байтов 0–255, до 16 МиБ |
| `IntBuffer` | Изменяемый массив Int64, до 1 000 000 элементов |
| `FloatBuffer` | Изменяемый массив конечных Float64, до 1 000 000 элементов |
| `Task` | Непрозрачный дескриптор задачи |

Арифметика Int: `+ - * / %`, Float: `+ - * /`. Унарный минус, сравнения, `&& || !` (`and or not`) и составные присваивания. Целое деление округляется к нулю; переполнение, деление на ноль и неконечные Float — ошибки. Преобразования `int_to_float`, `float_to_int` явные. Binary64 не обеспечивает точную десятичную арифметику.

## Управление и структуры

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

`for i in n` и `for i in 0..n` идут от 0 до n−1; `..=` включает правую границу. `break` и `continue` работают в циклах. `match` вычисляет значение один раз, проверяет равные скалярные варианты по порядку, `else` необязателен. Структуры: 1–4 поля `Int`, `Bool` или `Float`, позиционный конструктор, копирование по значению. Вложенные структуры, управляемые поля и массивы структур пока не поддерживаются. `type` — ещё один вариант объявления псевдонима типа.

## Строки, массивы и файлы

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

Строки: `len`, `string_byte_length`, `string_byte_at`, `int_to_string`, `string_find`, `string_slice`, конкатенация `+`. Индексы и длина считаются в байтах, не в символах Unicode. Поиск возвращает `−1`, если подстроки нет, и `0` для пустой подстроки. Строки до 16 МиБ используют общее неизменяемое хранилище.

При присваивании буферы разделяют изменяемое хранилище. `let` запрещает заменить ссылку, но не изменять массив. Индексы с нуля проверяются. `for v in buffer` запоминает исходную длину; уменьшение буфера во время обхода может вызвать ошибку.

- Байт: `buffer_new`, `buffer_push`, `buffer_length`, `buffer_get`, `buffer_set`, `buffer_clear`, `buffer_count`, `buffer_append_string`, `buffer_from_string`, `buffer_to_string`.
- Int: `int_buffer_new`, `int_buffer_filled(count,value)`, `int_buffer_push`, `int_buffer_length`, `int_buffer_get`, `int_buffer_set`, `int_buffer_pop`, `int_buffer_clear`, `int_buffer_fill`, `int_buffer_add_scalar`, `int_buffer_sum`, `int_buffer_dot`.
- Float: `float_buffer_new`, `float_buffer_filled(count,value)`, `float_buffer_push`, `float_buffer_length`, `float_buffer_get`, `float_buffer_set`, `float_buffer_pop`, `float_buffer_clear`, `float_buffer_fill`, `float_buffer_sum`, `float_buffer_dot`, `float_buffer_scale`, `float_buffer_add_scalar`.

Суммы и dot проверяют каждый промежуточный результат и произведение; dot требует одинаковых длин. Пакетное изменение проверяет значения до записи. Файлы: `file_read`, `file_write`, `file_read_text`, `file_write_text`. Содержимое — байты без преобразования кодировки и перевода строк. Пути UTF-8 и обычные права доступа Windows. Ограничение 16 МиБ. Запись обрезает файл и не является атомарной.

## Сеть, таймеры, многопоточность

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
    // Явный сетевой запрос; возвращает тело для статуса 2xx.
    // println(http_get("https://example.com"));
    return 0;
}
```

`http_get(url)` и `http_post(url,json)` работают с HTTP/HTTPS через WinHTTP, системной проверкой TLS, до 8 МиБ запроса/ответа. Автоматические cookies, редиректы, авторизация и прокси не используются. Статус не 2xx — ошибка. Присутствуют ограниченные таймауты этапов и чтения. Это не полноценный HTTP-сервер или асинхронный сетевой стек.

`print`, `println`, `say`, `sayline`, `abs`, `min`, `max`, `math_sign`, `math_clamp`, `random`, `clock_ms`, `clock_us`, `thread_id`, `sleep_ms` доступны в рамках поддерживаемого бэкенда. Часы измеряют прошедшее время, а не календарную дату.

Нативные `spawn`/`join`: до четырёх скалярных аргументов, результат Int; 4 переиспользуемых потока, 64 задачи в очереди, 4096 живых дескрипторов. В рабочих функциях нет общих изменяемых буферов, строк, сети, файлового ввода-вывода, FFI, таймеров, вложенных задач, печати. Владение дескрипторами автоматическое; при нормальном выходе очередь завершается. GPGPU: `gpu_available()` и `gpu_vector_add(a,b)` через OpenCL в VM при наличии подходящего драйвера; не автоматический перенос на GPU. SIMD: `simd_dot4_i16`, `simd_dot8_i16` с проверяемыми 16-битными аргументами.

## Модули

`math.tvn`:
```tvn
pub fn twice(x:Int):Int {return x*2;}
```

`main.tvn`:
```tvn
import "math.tvn" as math;
fn main():Int {println(math.twice(7));return 0;}
```

Импорты — явные локальные `.tvn`-пути в пределах каталога входного файла. Псевдонимы квалифицируют публичные функции и структуры; приватные имена остаются локальными. Автоматической загрузки сетевых зависимостей нет. Чтение байткода форматов 13–23; формат записи зависит от использованных функций.

## Нативные DLL и FFI

`library.tvn` (без `main`):

```tvn
fn count_bytes(data:ByteBuffer,value:Int):Int {return buffer_count(data,value);}
fn score(base:Int, bonus:Int):Int {return base+bonus*3;}
```

```powershell
talven dll library.tvn -o extension.dll
```

Рядом с DLL создаются C-заголовок и import library. Экспорты `talven_fn_name`. Скалярный ABI: Int=`int64_t`, Bool=`uint32_t` (0/1), Float=`double`, Unit=только статус. Выходной параметр записывается только при успехе. Статусы: 0 — успех, 1 — неверный аргумент, 2 — переполнение/неконечный результат, 3 — деление на ноль, 4 — лимит глубины. Вызывающая сторона обязана предоставить корректную выровненную память.

**Заимствованные массивы без копирования:** `ByteBuffer`=`const uint8_t*` + `uint64_t count`; `IntBuffer`=`const int64_t*` + count; `FloatBuffer`=`const double*` + count. Длина в элементах. Вызывающая сторона владеет доступной стабильной памятью до возврата функции, null допустим только при нулевой длине, 64-битные элементы выровнены. DLL может читать длину и индексы, выполнять count/sum/dot и циклы, но не изменять, расширять, возвращать или удерживать буферы. Память под вход не копируется и не выделяется. Скалярный ABI v1 сохранён; библиотека с заимствованием экспортирует `talven_span_abi_version() == 1`. Смешанные DLL ограничены 120 локальными/операндными слотами, скалярные — 256. До 32 параметров, глубина 64.

C++:
```cpp
#include "extension.h"
int64_t output=0;
int32_t status=talven_fn_count_bytes(data,length,42,&output);
```

Вызов локальной DLL из Talven:

```tvn
extern fn score(base:Int,bonus:Int):Int from "extension.dll";
fn main():Int {println(score(100,15));return 0;}
```

`extern fn` пока ограничен 0–4 скалярными параметрами и скалярным/Unit результатом. Runtime проверяет версию и метку сигнатуры. Пути DLL локальны относительно исполняемого артефакта. Используйте только доверенные DLL: они нативны и не изолированы. Заимствованные массивы предназначены для C-совместимых вызывающих приложений, не произвольных DLL-сигнатур. Интеграция модулей выполняется на уровне исходников и сборки, не подменой работающих чужих процессов.

## Команды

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

Уровни O0–O4 (по умолчанию O2); `-Ofast` — псевдоним O4, не отключающий проверки арифметики/TLS. O4 использует SSA там, где это возможно. VM и native сохраняют проверяемые семантики; неподдерживаемые функции native диагностируются. В 5.0.0 ещё нет трассирующего GC, обобщений, классов, неограниченного async runtime и полной пакетной экосистемы.
