## Golang

- **Синтаксис языка**: пакеты, объявление переменных, константы, iota, if/for/range/switch/break/defer, указатели, передача по значению/ссылке, версионирование.
- **Типы данных**:
  - Базовые: bool, целые (int, int64, uint), float, string, rune, byte.
  - Zero value: нулевые значения типов, отличие от nil.
  - Приведение типов: явное приведение, type assertion (`v.(T)`), type switch.
  - Составные: struct, вложенные struct, теги (json, yaml).
  - Алиасы и новые типы: `type MyInt int`, отличие type alias от new type.
  - Сравнение: какие типы сравнимы, `==` vs `reflect.DeepEqual`.
- **Коллекции**:
  - Массив и slice: отличие array vs slice, len, cap, append, срезы (`s[low:high]`).
  - Map: создание, чтение/запись, `v, ok := m[k]`, итерация range.
  - Внутреннее устройство: slice как ссылка на массив, рост append, хэш-таблица map (базово).
  - Копирование: `copy()`, shallow copy slice, что копируется при присваивании.
  - nil vs empty: nil slice/map vs пустые, сериализация в JSON.
  - Стандартные контейнеры: когда использовать `[]T`, `map[K]V`, очередь через channel/slice.
  - Итерация: range по slice/map/string, захват переменной в range (типичная ошибка и в какой версии Go её убрали).
- **Ошибки**:
  - Основы: error как значение, `if err != nil`, возврат ошибок из функций.
  - Создание: `errors.New`, `fmt.Errorf`, пользовательские типы ошибок.
  - Оборачивание: `%w`, цепочка ошибок, `errors.Unwrap`.
  - Проверка: `errors.Is`, `errors.As`.
  - panic/recover: когда уместен panic, recover (ограниченно).
  - Практика: не глотать ошибки, не терять контекст, логирование vs return.
- **ООП в Go**:
  - Struct: объявление, поля, литералы, вложенность.
  - Методы: receiver `(t T)` vs `(t *T)`, когда pointer receiver.
  - Композиция: встраивание struct (embedding), композиция вместо наследования.
  - Интерфейсы: неявная реализация, маленькие интерфейсы, `io.Reader`/`io.Writer`.
  - Инкапсуляция: экспорт через заглавную букву, пакеты как граница видимости.
  - Полиморфизм: через интерфейсы, dependency injection.
  - Отличия от классического ООП: нет наследования классов, нет перегрузки методов, нет this/super.
- **Concurrency**: goroutine, channel, select, context (cancel, timeout, values); sync.WaitGroup, sync.Mutex/RWMutex, sync.Once; data races (`-race`, типичные гонки); worker pool, graceful shutdown, backpressure (базово).
- **Промышленная разработка на Go**: net/http (handlers, middleware, таймауты, graceful shutdown); encoding/json, валидация, OpenAPI-контракт; structured logging (slog/zap), метрики, OpenTelemetry (базово); database/sql + context, транзакции, пулы соединений.

---

## Шпаргалки

### 1. Синтаксис языка

**Пакеты**
- Каждый файл начинается с `package X`; `package main` + функция `main()` — точка входа исполняемого бинарника, остальные пакеты — библиотеки.
- `import` по полному пути модуля (`import "github.com/user/repo/pkg"`), группировка через круглые скобки.
- `init()` — необязательная функция в пакете, выполняется автоматически при инициализации пакета, **до** `main()`; может быть несколько `init()` в одном файле и в разных файлах пакета — выполняются в порядке компиляции файлов.
- `import _ "pkg"` — blank import, нужен только ради побочного эффекта `init()` пакета (регистрация драйвера БД, `net/http/pprof`), без использования самого пакета напрямую.

```go
package main

import (
    "fmt"
    _ "net/http/pprof" // только ради side-effect init() — регистрации хендлеров
)

var x = compute() // инициализация пакетных переменных — до init()

func init() {
    fmt.Println("init: настройка перед main")
}

func main() {
    fmt.Println("main:", x)
}
// порядок выполнения: инициализация пакетных переменных → init() → main()
```

**Переменные**
- `var x int` — с zero value; `var x int = 5` или `var x = 5` (тип выводится); `x := 5` — короткое объявление, **только внутри функций**, не на уровне пакета.
- Множественное объявление: `var a, b int`, `a, b := 1, 2`.

```go
var (
    name string
    age  int = 18
)

x := 10
if x := 20; x > 5 { // это НОВАЯ переменная x, затеняет (shadow) внешнюю — частая ловушка
    fmt.Println(x) // 20
}
fmt.Println(x) // 10 — внешний x не изменился

// классическая ловушка с shadowing через :=
func doSomething() (err error) {
    if val, err := compute(); err != nil { // это НОВЫЙ err, локальный для if — затеняет именованный возврат
        return err // здесь всё ок, вернёт правильную ошибку
    } else {
        _ = val
    }
    return nil // но если забыть return внутри if — внешний named err так и останется nil
}
```

**Константы**
- `const` — значение известно на этапе компиляции, `:=` для констант не работает.
- Нетипизированные константы (`const Pi = 3.14`) гибче типизированных — неявно приводятся к нужному типу в контексте использования (`float32`, `float64`); типизированная константа (`const Pi float64 = 3.14`) — жёстко фиксированного типа.

```go
const MaxRetries = 5      // нетипизированная — можно использовать и как int, и как int64, и т.д.
const Timeout time.Duration = 30 // типизированная — всегда time.Duration
```

**iota**
- Счётчик внутри блока `const`, стартует с 0, увеличивается на 1 на каждой новой строке — стандартный способ сделать enum-подобные последовательности (в Go нет отдельного типа enum).

```go
type Weekday int

const (
    Sunday Weekday = iota // 0
    Monday                 // 1 (повторяет выражение с iota предыдущей строки)
    Tuesday                // 2
    Wednesday              // 3
)

// частый паттерн — битовые флаги через сдвиг
const (
    FlagRead    = 1 << iota // 1 << 0 = 1
    FlagWrite               // 1 << 1 = 2
    FlagExecute              // 1 << 2 = 4
)
perms := FlagRead | FlagWrite // 3 — комбинация флагов через OR
```

**if / for / range / switch / break / defer**
- В Go только один цикл — `for` (замена `while`/`do-while`): `for cond {}`, `for {}` (бесконечный), `for i := 0; i < n; i++ {}`.
- `switch` — **без fallthrough по умолчанию** (в отличие от C/Java), выполняется только совпавший `case`; явный `fallthrough` — редкое исключение. Можно `switch` без выражения (`switch { case x > 10: ... }`) — читается как цепочка if-else.
- `defer` — откладывает вызов до выхода из функции; несколько `defer` выполняются в порядке **LIFO** (последний defer — первым исполнится); аргументы `defer`-вызова вычисляются **сразу** в момент объявления `defer`, а не в момент фактического выполнения.

```go
// switch без fallthrough — исполняется только один case
switch status {
case 200, 201: // несколько значений через запятую — тоже ок
    fmt.Println("success")
case 404:
    fmt.Println("not found")
default:
    fmt.Println("other")
}

// defer: LIFO-порядок
func demo() {
    defer fmt.Println("1") // выполнится последним
    defer fmt.Println("2")
    defer fmt.Println("3") // выполнится первым
}
// вывод: 3 2 1

// defer: аргументы вычисляются сразу, а не при исполнении
func demo2() {
    x := 1
    defer fmt.Println("deferred x:", x) // x=1 зафиксирован ЗДЕСЬ
    x = 2
    fmt.Println("current x:", x) // 2
}
// вывод: "current x: 2", затем "deferred x: 1"

// частая ловушка: defer в цикле накапливается до конца всей функции, а не тела итерации
func processFiles(names []string) {
    for _, name := range names {
        f, _ := os.Open(name)
        defer f.Close() // все файлы закроются только после ВСЕЙ функции, не после каждой итерации —
        // при большом списке файлов это может исчерпать лимит открытых файловых дескрипторов
    }
}
// правильно — вынести обработку файла в отдельную функцию, чтобы defer сработал раньше:
func processFile(name string) {
    f, _ := os.Open(name)
    defer f.Close() // закроется сразу по выходу из processFile
    // ...
}
```

**Указатели**
- `&x` — взять адрес переменной, `*p` — разыменовать указатель. В Go **нет арифметики указателей** (нельзя `p++`), в отличие от C.
- Передача по значению — копируется весь объект (в т.ч. большая struct); передача по указателю — копируется только адрес (8 байт), функция может менять оригинал.

```go
func swap(a, b *int) {
    *a, *b = *b, *a
}

x, y := 1, 2
swap(&x, &y)
fmt.Println(x, y) // 2 1

// new(T) — выделяет память под T, возвращает указатель на zero value
p := new(int)   // *int, указывает на 0
q := &MyStruct{} // более идиоматичный способ для struct
```

**Версионирование**
- `go.mod` — манифест модуля: имя модуля, минимальная версия Go (`go 1.22`), зависимости с семверными версиями (`require github.com/pkg v1.2.3`).
- `go.sum` — контрольные суммы зависимостей для воспроизводимой сборки (защита от подмены пакета).
- Semantic import versioning: начиная с v2, путь импорта обязан включать версию (`github.com/user/repo/v2`) — так две несовместимые major-версии одного модуля могут одновременно использоваться в графе зависимостей.

```
module github.com/company/service

go 1.22

require (
    github.com/gin-gonic/gin v1.9.1
    golang.org/x/sync v0.5.0
)
```

---

### 2. Типы данных

**Базовые типы**
| Тип | Что это | Размер/нюанс |
|---|---|---|
| `bool` | true/false | 1 байт |
| `int`, `uint` | целое, платформо-зависимый размер | 32 или 64 бита в зависимости от архитектуры |
| `int8/16/32/64`, `uint8/16/32/64` | целое фиксированного размера | явный контроль размера |
| `byte` | алиас для `uint8` | обычно один байт данных/текста |
| `rune` | алиас для `int32` | один Unicode code point |
| `float32`, `float64` | числа с плавающей точкой | `float64` — дефолт для литералов |
| `string` | иммутабельная последовательность байт (обычно UTF-8) | нельзя менять `s[0] = 'x'` — только пересоздать строку |

```go
s := "привет" // UTF-8: кириллица — 2 байта на символ

fmt.Println(len(s)) // 12 — длина в БАЙТАХ, не в символах!

for i, r := range s { // range по string даёт rune и байтовый индекс символа
    fmt.Println(i, r, string(r))
}
// индексы будут 0, 2, 4, 6... (не 0,1,2,3), потому что кириллица занимает по 2 байта

runes := []rune(s) // явное преобразование в слайс рун — теперь len(runes) == 6, посимвольный доступ корректен
```

**Zero value**
- У любой переменной без явной инициализации — своё нулевое значение, а не "мусор", как в C.

| Тип | Zero value |
|---|---|
| числовые | `0` / `0.0` |
| `bool` | `false` |
| `string` | `""` |
| pointer, slice, map, channel, func, interface | `nil` |
| struct | все поля — их собственные zero value |

```go
var i int        // 0
var s string      // ""
var p *int        // nil
var sl []int       // nil (это НЕ то же самое, что []int{}, см. раздел "nil vs empty")
var m map[string]int // nil

type Point struct{ X, Y int }
var pt Point // Point{X: 0, Y: 0} — рекурсивно применяется к каждому полю
```

**Приведение типов**
- Явное преобразование `T(x)` — работает только между совместимыми типами (числовые между собой, `string`↔`[]byte`/`[]rune`); неявных преобразований в Go нет вообще, даже `int32` в `int64` нужно приводить явно.
- Type assertion `v.(T)` — извлечение конкретного типа из `interface{}`/`any`; **паникует**, если тип не совпал. Безопасная форма — `v, ok := x.(T)`.
- Type switch — проверка сразу нескольких возможных типов.

```go
var x int32 = 10
var y int64 = int64(x) // явное приведение обязательно

var i any = "hello"
s := i.(string)       // ok, "hello"
// n := i.(int)        // panic: interface conversion: interface {} is string, not int
n, ok := i.(int)      // безопасно: ok == false, n == 0 (zero value)

switch v := i.(type) {
case string:
    fmt.Println("это строка:", v)
case int:
    fmt.Println("это число:", v)
default:
    fmt.Println("неизвестный тип")
}
```

**Составные типы (struct)**
- Именованная коллекция полей произвольных типов; поля могут быть вложенными struct (композиция), у каждого поля можно задать тег — метаданные для рефлексии (используются `encoding/json`, `encoding/yaml`, ORM-библиотеками и т.д. для управления сериализацией/маппингом).
- Литерал struct можно заполнять именованными полями (порядок не важен, можно пропускать поля — останутся zero value) или позиционно (обязательно все поля по порядку объявления — хрупко к рефакторингу).

```go
type Address struct {
    City string
    Zip  string
}

type User struct {
    ID      int
    Name    string  `json:"name"`
    Email   string  `json:"email,omitempty"` // omitempty — не включать поле в JSON, если оно zero value
    Address Address `json:"address"`         // вложенный struct
}

u := User{ID: 1, Name: "Alice", Address: Address{City: "Moscow"}} // именованные поля — порядок не важен
u2 := User{2, "Bob", "", Address{}}                                // позиционные — порядок обязателен, хрупко к изменениям структуры
```

**Алиасы и новые типы**
- `type B = A` (alias, со знаком `=`) — B и A буквально один и тот же тип, взаимозаменяемы везде без преобразования.
- `type B A` (new type, без `=`) — B **новый, отдельный** тип с тем же underlying representation, что и A; требует явного приведения при переходе между ними, но зато может иметь собственные методы.

```go
type Celsius = float64 // alias — просто другое имя для float64
var c Celsius = 36.6
var f float64 = c // ok без приведения — это буквально один и тот же тип

type Meters float64 // new type — отдельный тип
var m Meters = 100
// var f2 float64 = m // ошибка компиляции: нельзя без приведения
var f2 float64 = float64(m) // нужно явно

func (m Meters) ToFeet() float64 { return float64(m) * 3.28 } // у new type можно завести методы, у alias — нельзя
```

**Сравнение**
- Сравнимы (`==`/`!=`, можно как ключ map): числовые, `bool`, `string`, указатели (сравнение по адресу), каналы, `struct` — если сравнимы **все** его поля, `array` — если сравним тип элемента.
- **Не сравнимы**: `slice`, `map`, `func` (кроме сравнения с `nil`) — попытка `==` не скомпилируется.
- `==` для указателей сравнивает **адреса**, а не содержимое; для содержательного сравнения сложных структур (включая slice/map внутри) — `reflect.DeepEqual`.

```go
type Point struct{ X, Y int }
p1, p2 := Point{1, 2}, Point{1, 2}
fmt.Println(p1 == p2) // true — struct сравним, если сравнимы все поля

// s1 := []int{1, 2}
// s2 := []int{1, 2}
// s1 == s2 // ошибка компиляции: slice can only be compared to nil

fmt.Println(reflect.DeepEqual([]int{1, 2}, []int{1, 2})) // true — глубокое сравнение содержимого

a, b := &Point{1, 2}, &Point{1, 2}
fmt.Println(a == b)  // false — разные адреса в памяти
fmt.Println(*a == *b) // true — сравниваются значения, на которые указывают
```

---

### 3. Коллекции

**Массив и slice**
- Полная детализация array vs slice (заголовок `{ptr,len,cap}`, копирование по значению у array) — см. раздел "Структуры данных и алгоритмы" в шпаргалке по фундаментальным знаниям.
- Здесь — практический синтаксис: `len`, `cap`, `append`, срезы `s[low:high]`, и полное трёхиндексное срезание `s[low:high:max]` для явного контроля `cap` результата.

```go
s := make([]int, 3, 10) // len=3, cap=10
s = append(s, 4)        // len=4, cap=10 (переиспользован существующий cap)

sub := s[1:3]   // len=2, cap=9 (cap считается от low до конца ИСХОДНОГО cap, не до high!)
// это источник неожиданных side-эффектов: append к sub может перезаписать данные исходного s

// трёхиндексный срез — явно ограничивает cap результата, чтобы append не "дотягивался" до чужих данных
safeSub := s[1:3:3] // len=2, cap=2 — append(safeSub, x) точно создаст новый массив, не заденет s
```

**Map**
- Хэш-таблица `map[K]V`, создаётся через `make` или литералом; чтение отсутствующего ключа не паникует, а возвращает zero value типа `V` — отсюда важность идиомы "comma-ok" (`v, ok := m[k]`) для различения "ключа нет" от "значение — честный zero value".
- Подробности внутреннего устройства (бакеты, коллизии, рост) — см. шпаргалку "Структуры данных и алгоритмы".

```go
m := make(map[string]int)
m["a"] = 1

v, ok := m["b"] // ok=false, v=0 (zero value) — идиоматичная проверка наличия ключа
delete(m, "a")  // безопасно вызывать даже для отсутствующего ключа — не паникует

for k, v := range m { // порядок ИТЕРАЦИИ рандомизирован намеренно на каждый запуск
    fmt.Println(k, v)
}
```

**Внутреннее устройство**
- Подробный разбор `hmap`/`bmap`, tophash, load factor, incremental growth — см. шпаргалку "Структуры данных и алгоритмы" (раздел про хэш-таблицы), там же — устройство slice как view поверх массива.

**Копирование**
- `copy(dst, src)` — копирует `min(len(dst), len(src))` элементов, возвращает фактическое число скопированных.
- Присваивание struct копирует **все поля**, но если среди полей есть slice/map/pointer — копируется только их заголовок/адрес (shallow copy), а underlying данные остаются общими.

```go
src := []int{1, 2, 3}
dst := make([]int, 2)
n := copy(dst, src) // n == 2, dst == [1, 2] — src[2] не поместился

type Wrapper struct {
    Items []int
}

w1 := Wrapper{Items: []int{1, 2, 3}}
w2 := w1        // копия struct, но Items — тот же underlying array
w2.Items[0] = 999
fmt.Println(w1.Items[0]) // 999 — изменился и w1, потому что slice скопирован "по заголовку"
```

**nil vs empty**
- `nil`-slice/map и "пустой" (`[]T{}`/`map[K]V{}`) внешне неотличимы по `len()`, но это разные значения (`== nil` даёт разный результат) — важно, когда поведение зависит именно от nil-проверки (например, сериализация).

```go
var nilSlice []int       // nil
emptySlice := []int{}    // не nil, просто пустой

fmt.Println(nilSlice == nil)   // true
fmt.Println(emptySlice == nil) // false
fmt.Println(len(nilSlice), len(emptySlice)) // 0 0 — по длине неотличимы

// разница проявляется при JSON-сериализации:
b1, _ := json.Marshal(nilSlice)
b2, _ := json.Marshal(emptySlice)
fmt.Println(string(b1)) // null
fmt.Println(string(b2)) // []
// для API это важно: клиент может ожидать "[]", а не "null" в ответе
```

**Стандартные контейнеры**
- `[]T` — когда важен порядок и доступ по индексу.
- `map[K]V` — когда нужен быстрый доступ по ключу, порядок не важен.
- Очередь на `chan T` — когда нужна многопоточная передача данных между горутинами (не просто хранение, а producer/consumer).

**Итерация**
- `range` работает над slice/array (индекс+значение), map (ключ+значение, порядок рандомизирован), string (байтовый индекс+rune) и channel (только значение, до закрытия). Значение, отдаваемое `range`, — всегда **копия** элемента, изменение `v` внутри цикла не меняет исходную коллекцию (для slice структур мутировать нужно через индекс `nums[i]`, а не через `v`).

```go
nums := []int{10, 20, 30}
for i := range nums { }          // только индекс
for i, v := range nums { }        // индекс + значение (значение — КОПИЯ элемента)
for _, v := range nums { }        // только значение

// классическая ловушка ДО Go 1.22: переменная цикла переиспользуется на каждой итерации
funcs := make([]func(), 0)
for _, v := range nums {
    funcs = append(funcs, func() { fmt.Println(v) })
}
for _, f := range funcs {
    f()
}
// до Go 1.22: выведет "30 30 30" — все замыкания захватили ОДНУ и ту же переменную v,
// на момент вызова она уже равна последнему значению из цикла
// с Go 1.22+: выведет "10 20 30" — теперь каждая итерация range создаёт НОВУЮ переменную v
```

---

### 4. Ошибки

**Основы**
- `error` — встроенный интерфейс `interface { Error() string }`; идиома Go — возвращать ошибку последним значением и сразу проверять.

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 0)
if err != nil {
    return err // проверяем сразу после вызова, не откладываем
}
```

**Создание**
- `errors.New` — для статичного неизменного текста ошибки (часто как sentinel-переменная пакета, чтобы вызывающий код мог сравнить `errors.Is(err, ErrX)`); `fmt.Errorf` — когда нужно подставить динамические данные в сообщение. Кастомный тип ошибки (struct, реализующий `Error() string`) — когда вызывающему коду нужны не только текст, а структурированные данные об ошибке (какое поле не прошло валидацию и т.п.).

```go
var ErrNotFound = errors.New("not found") // sentinel error — статическое сравнимое значение

err := fmt.Errorf("user %d: %s", userID, "invalid state") // форматированная ошибка

// пользовательский тип ошибки — когда нужны структурированные данные, а не просто текст
type ValidationError struct {
    Field string
    Msg   string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed on %s: %s", e.Field, e.Msg)
}
```

**Оборачивание**
- `%w` в `fmt.Errorf` — оборачивает исходную ошибку, сохраняя её в "цепочке", в отличие от `%v`/`%s`, которые просто вставляют текст и теряют исходный тип.

```go
func loadUser(id int) error {
    err := db.Query(id)
    if err != nil {
        return fmt.Errorf("loadUser: %w", err) // добавили контекст, но сохранили исходную ошибку в цепочке
    }
    return nil
}

unwrapped := errors.Unwrap(err) // достать на один уровень исходную обёрнутую ошибку
```

**Проверка**
- `errors.Is(err, target)` — проверяет, есть ли в цепочке оборачивания ошибка, равная `target` (или реализующая `Is(error) bool`) — используется для sentinel-ошибок.
- `errors.As(err, &target)` — ищет в цепочке ошибку **конкретного типа** и, если найдена, записывает её в `target` — используется для доступа к полям кастомной ошибки.

```go
if errors.Is(err, sql.ErrNoRows) { // работает, даже если err обёрнут несколько раз через %w
    return ErrNotFound
}

var valErr *ValidationError
if errors.As(err, &valErr) { // достаём конкретный тип из цепочки, даже если err обёрнут
    fmt.Println("invalid field:", valErr.Field)
}
```

**panic/recover**
- `panic` — останавливает нормальное исполнение, разматывает стек, выполняя `defer` по пути; `recover()` работает **только** внутри `defer` и гасит панику.
- Уместен `panic` для по-настоящему невосстановимых программистских ошибок (нарушение инварианта, ошибка инициализации), а не как замена `error` для штатных сбоев (не найден файл, невалидный ввод — это `error`).
- Частый практический паттерн — `recover` на границе (например, HTTP middleware), чтобы паника в одном запросе не уронила весь процесс.

```go
func safeHandler(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                log.Printf("recovered from panic: %v", rec)
                http.Error(w, "internal error", http.StatusInternalServerError)
            }
        }()
        next(w, r)
    }
}
```

**Практика**
- Не глотать ошибку молча (`_ = err` без причины); добавлять контекст при пробросе наверх (`%w` + что делали); логировать **один раз**, там, где ошибку реально обрабатывают (возвращают пользователю/делают retry), а не на каждом уровне стека вызовов — иначе один сбой превращается в десяток одинаковых записей в логе.

---

### 5. ООП в Go

Подробный разбор struct/методов/embedding/интерфейсов/DI с примерами "плохо/хорошо" — см. шпаргалку "Парадигмы и архитектура" (раздел "ООП в Go" и "SOLID на практике"). Здесь — специфичные синтаксические нюансы, которые не были разобраны там.

**Method set и удовлетворение интерфейса**
- Метод, объявленный с pointer receiver `(t *T)`, входит в method set **только у `*T`**, не у `T`. Метод с value receiver `(t T)` — входит в method set и у `T`, и у `*T`.
- Практическое следствие: если хотя бы один метод типа объявлен с pointer receiver, то только `*T` (не `T`) удовлетворяет интерфейсу, требующему этот метод.

```go
type Speaker interface{ Speak() string }

type Dog struct{}
func (d *Dog) Speak() string { return "Woof" } // pointer receiver

var s Speaker = &Dog{} // ok
// var s2 Speaker = Dog{} // ошибка компиляции: Dog не реализует Speaker (Speak имеет pointer receiver)
```

**Nil-интерфейс — классическая ловушка**
- Интерфейс, хранящий типизированный `nil`-указатель, сам **не равен** `nil` — интерфейс состоит из пары (тип, значение), и тип у него не пустой, даже если значение — nil.

```go
type MyError struct{}
func (e *MyError) Error() string { return "my error" }

func doSomething() error {
    var err *MyError = nil
    if false { // допустим, ошибки не произошло
        err = &MyError{}
    }
    return err // ВНИМАНИЕ: возвращаем typed nil *MyError, обёрнутый в error
}

err := doSomething()
fmt.Println(err == nil) // false! хотя err "по сути" nil — потому что интерфейс хранит (тип=*MyError, значение=nil)

// правильно — возвращать буквально nil интерфейса, если ошибки не было:
func doSomethingRight() error {
    var err *MyError
    if false {
        err = &MyError{}
        return err
    }
    return nil // явный nil интерфейса, а не typed nil
}
```

**Конфликты при embedding**
- Если внешний struct явно объявляет метод/поле с тем же именем, что и у встроенного типа — внешний **побеждает** (shadowing).
- Если два разных embedded-типа на одном уровне вложенности имеют одинаковое имя метода/поля — обращение напрямую **неоднозначно** (compile error), нужна явная квалификация через имя встроенного типа.

```go
type A struct{}
func (A) Hello() string { return "A" }

type B struct{}
func (B) Hello() string { return "B" }

type C struct {
    A
    B
}

c := C{}
// c.Hello() // ошибка компиляции: ambiguous selector c.Hello
c.A.Hello() // нужно явно указать, от какого встроенного типа брать метод
```

---

### 6. Concurrency

**Goroutines**
- Лёгкий поток исполнения, управляемый рантаймом Go (не операционной системой напрямую), запускается ключевым словом `go` перед вызовом функции — вызывающий код не блокируется и продолжает выполняться дальше, не дожидаясь завершения горутины.

```go
go func() {
    fmt.Println("работает параллельно")
}()
// горутина — лёгкий поток, управляемый рантаймом Go (см. GMP-модель в разделе "Производительность")
```

**Channels**
- Типизированный канал для передачи данных между горутинами с встроенной синхронизацией ("не пишите данные через общую память, передавайте память через канал" — известная идиома Go). Unbuffered-канал синхронизирует отправителя и получателя (Send ждёт готового Receive); buffered — позволяет отправить до N значений, не дожидаясь чтения. Направленные типы (`chan<-`, `<-chan`) в сигнатурах функций документируют, разрешено ли конкретной функции только писать или только читать.

```go
ch := make(chan int)       // unbuffered — Send блокируется, пока кто-то не сделает Receive
buffered := make(chan int, 10) // buffered — Send блокируется только когда буфер полон

var sendOnly chan<- int = ch // директивный тип — только отправка (обычно в сигнатуре функции)
var recvOnly <-chan int = ch // только приём

close(ch) // закрыть канал — сигнал "больше данных не будет"
v, ok := <-ch // ok == false, если канал закрыт И пуст

for v := range ch { // читает, пока канал не закрыт и не опустошён — выходит из цикла автоматически
    fmt.Println(v)
}
```

**Select**
- Ждёт готовности сразу нескольких канальных операций (чтение/запись) и исполняет ту, что оказалась готова первой; если готовы сразу несколько — выбор случаен. С `default` становится неблокирующим (проверить "готово ли что-то прямо сейчас, не дожидаясь"); с `time.After` — стандартный способ добавить таймаут ожидания.

```go
select {
case v := <-ch1:
    fmt.Println("from ch1:", v)
case ch2 <- 5:
    fmt.Println("sent to ch2")
case <-time.After(2 * time.Second): // таймаут — сработает, если ничего не случилось за 2 секунды
    fmt.Println("timeout")
default: // делает select неблокирующим — сработает, если ни один case не готов сразу
    fmt.Println("nothing ready")
}
```

**Context**
- `context.Background()` — корневой контекст (в `main`, на верхнем уровне запроса); `context.TODO()` — заглушка, когда контекст пока не решён, но должен быть.
- `WithCancel`/`WithTimeout`/`WithDeadline` — порождают дочерний контекст с возможностью отмены; `WithValue` — передача request-scoped данных (не для опциональных параметров функций).
- Правило: `context.Context` передаётся **явным первым аргументом** функции, никогда не хранится в struct.

```go
func fetchData(ctx context.Context, url string) ([]byte, error) {
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel() // всегда вызывать cancel, даже если таймаут не наступил — иначе утечка ресурсов таймера

    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, err // сюда попадём и при истечении ctx — ошибка будет context.DeadlineExceeded
    }
    defer resp.Body.Close()
    return io.ReadAll(resp.Body)
}

// проверка отмены внутри долгой работы
select {
case <-ctx.Done():
    return ctx.Err() // context.Canceled или context.DeadlineExceeded
default:
    // продолжаем работу
}
```

**sync-примитивы**
- `sync.WaitGroup` — дождаться завершения известного числа горутин (счётчик: `Add` увеличивает, `Done` уменьшает, `Wait` блокируется до нуля). `sync.Mutex`/`sync.RWMutex` — эксклюзивный доступ к общим данным (RWMutex дополнительно допускает параллельных читателей, если сейчас нет писателя). `sync.Once` — гарантированно однократное выполнение (типичный случай — ленивая инициализация синглтона), безопасно при параллельном вызове из многих горутин.

```go
var wg sync.WaitGroup
for i := 0; i < 5; i++ {
    wg.Add(1) // Add ДО запуска горутины, не внутри неё — иначе гонка с Wait
    go func(id int) {
        defer wg.Done()
        // работа
    }(i)
}
wg.Wait() // блокируется, пока все Done() не будут вызваны

var mu sync.Mutex
mu.Lock()
// критическая секция
mu.Unlock()

var rw sync.RWMutex
rw.RLock()  // несколько читателей одновременно — ок
rw.RUnlock()
rw.Lock()   // писатель — эксклюзивный доступ, ждёт всех читателей
rw.Unlock()

var once sync.Once
once.Do(func() { fmt.Println("выполнится только один раз, сколько бы горутин ни вызвали Do") })
```

**Data races**
- Гонка данных — когда две+ горутины обращаются к одной и той же переменной без синхронизации и хотя бы одно из обращений — запись; результат становится недетерминированным, а иногда рантайм-паникой (например, для map). Флаг `-race` включает детектор гонок, который инструментирует память и ловит такие обращения во время выполнения конкретного прогона (не находит гонки статически, только те, что реально произошли при исполнении).

```go
// гонка: две горутины пишут в counter без синхронизации
var counter int
var wg sync.WaitGroup
for i := 0; i < 1000; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        counter++ // не атомарно: read-modify-write — гонка
    }()
}
wg.Wait()
fmt.Println(counter) // недетерминированно, часто меньше 1000
```
```bash
go run -race main.go       # обнаружит гонку в рантайме на конкретном прогоне
go test -race ./...        # обязательно гонять в CI для конкурентного кода
```

**Worker pool**
- Фиксированное число горутин-воркеров читает задачи из общего канала и обрабатывает параллельно — ограничивает степень параллелизма (важно, если задачи дорогие по CPU/памяти/внешним соединениям, а бесконтрольный `go f()` на каждую задачу может исчерпать ресурсы).

```go
func workerPool(jobs <-chan int, results chan<- int, numWorkers int) {
    var wg sync.WaitGroup
    for w := 0; w < numWorkers; w++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs { // горутина-воркер читает, пока jobs не закрыт и не пуст
                results <- job * 2
            }
        }()
    }
    wg.Wait()
    close(results)
}
```

**Graceful shutdown**
- При получении сигнала остановки (SIGTERM от оркестратора вроде K8s, SIGINT от Ctrl+C) сервис должен не убивать себя мгновенно, а перестать принимать новые запросы и корректно доработать уже начатые, прежде чем завершиться — иначе клиенты получают обрывы соединений посреди запроса.

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()

    srv := &http.Server{Addr: ":8080"}
    go srv.ListenAndServe()

    <-ctx.Done() // блокируемся, пока не придёт SIGTERM/SIGINT

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    srv.Shutdown(shutdownCtx) // дожидается завершения текущих запросов, новые не принимает
}
```

---

### 7. Промышленная разработка на Go

**net/http**
- Стандартная библиотека сама по себе — полноценный HTTP-сервер, без обязательного стороннего фреймворка: `ServeMux` — роутер, middleware — обычные функции-обёртки над `http.Handler` (см. паттерн Decorator в шпаргалке "Парадигмы и архитектура"), таймауты — защита от медленных/зависших клиентов, удерживающих соединение бесконечно.

```go
mux := http.NewServeMux()
mux.HandleFunc("/users", usersHandler)

srv := &http.Server{
    Addr:         ":8080",
    Handler:      loggingMiddleware(mux), // middleware оборачивает весь роутер
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second, // защита от keep-alive соединений, висящих вечно
}
log.Fatal(srv.ListenAndServe())
```

**encoding/json**
- `Marshal`/`Unmarshal` работают через reflection и struct-теги `json:"..."`: экспортируемые поля сериализуются автоматически по имени поля (или по имени из тега, если задан), `omitempty` убирает поле из вывода при zero value. Сама библиотека проверяет только синтаксическую валидность JSON — бизнес-валидацию (обязательные поля, диапазоны значений) нужно делать отдельно после `Unmarshal`.

```go
type User struct {
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
}

b, _ := json.Marshal(User{Name: "Alice"}) // {"name":"Alice"} — Email пропущен (omitempty + zero value)

var u User
err := json.Unmarshal(b, &u) // передаём указатель — Unmarshal мутирует переданное значение

// валидация обычно отдельным шагом после Unmarshal (вручную или через validator-библиотеку),
// сам encoding/json валидирует только синтаксис JSON, не бизнес-правила
```

**Structured logging**
- Логи в виде структурированных key-value полей (а не свободного текста) — чтобы их можно было парсить и агрегировать в системах вроде ELK/Loki/Victoria Stack (искать по `user_id`, а не грепать текст). `slog` — часть стандартной библиотеки с Go 1.21, `zap`/`zerolog` — более производительные сторонние альтернативы, если логирование становится узким местом по нагрузке.

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil)) // slog — стандартная библиотека с Go 1.21
logger.Info("user created", "user_id", u.ID, "email", u.Email) // структурированные key-value поля, не строка

logger.With("request_id", reqID).Error("failed to save", "error", err)
// zap/zerolog — популярные альтернативы для более высокой производительности при большом объёме логов
```

**Метрики и OpenTelemetry (базово)**
- Метрики (числовые агрегаты — счётчики, latency-гистограммы) отвечают на вопрос "сколько/как быстро в среднем", в отличие от логов (что произошло конкретно в этом запросе) и трейсов (как запрос прошёл через цепочку сервисов). Prometheus client — библиотека для экспонирования метрик в формате, который Prometheus/VictoriaMetrics умеет собирать (scrape); OpenTelemetry — стандарт для трейсинга (и метрик/логов), позволяющий проследить один запрос через несколько микросервисов по общему trace ID.

```go
// Prometheus client — типичный способ экспонировать метрики
var requestsTotal = prometheus.NewCounterVec(
    prometheus.CounterOpts{Name: "http_requests_total"},
    []string{"method", "status"},
)
requestsTotal.WithLabelValues("GET", "200").Inc()

// OpenTelemetry — трейсинг запроса через несколько сервисов
ctx, span := tracer.Start(ctx, "fetchUser")
defer span.End()
```

**database/sql**
- Стандартный интерфейс доступа к реляционным БД в Go: `sql.Open` не устанавливает соединение сразу, а лишь готовит пул (реальное соединение — при первом запросе); настройки пула (`SetMaxOpenConns` и т.д.) важны, чтобы не открыть больше соединений, чем БД готова обслужить. Все операции принимают `context.Context` первым параметром (`...Context`-варианты методов) для таймаутов/отмены. Транзакция — обязательный паттерн `Begin` → `defer Rollback` → `Commit`: `Rollback` после успешного `Commit` — безопасный no-op, поэтому `defer` можно ставить сразу, не думая об условной логике отмены.

```go
db, _ := sql.Open("pgx", dsn)
db.SetMaxOpenConns(25)  // лимит одновременных соединений к БД
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(5 * time.Minute)

// транзакция — стандартный паттерн с defer Rollback (Commit "гасит" последующий Rollback)
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback() // если Commit успешно выполнился раньше — этот Rollback уже ничего не откатит (no-op)

if _, err := tx.ExecContext(ctx, "INSERT INTO orders(...) VALUES (...)"); err != nil {
    return err // defer откатит транзакцию
}
return tx.Commit()
```
