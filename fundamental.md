## Фундаментальные знания

- **Структуры данных и алгоритмы**: хэш-таблица, массив, список, множество, очередь; коллизии в хэш-таблице; виды и алгоритмы деревьев; сортировки; оценка сложности алгоритма (Big O), trade-offs между структурами.
- **Парадигмы и архитектура**: императивная/декларативная парадигмы; ООП в Go (композиция, интерфейсы, инкапсуляция пакетами); SOLID на практике; Clean code; базовые паттерны — Strategy/Adapter/Decorator (middleware), Repository/Service как границы ответственности; Clean/Hexagonal Architecture, DDD (bounded context, aggregates); паттерны Saga, Outbox, CQRS, Circuit Breaker; эволюция систем, миграции без даунтайма, управление техдолгом.
- **Производительность**: профилирование Go (pprof), GC, конкурентность, backpressure; capacity planning, оптимизация latency/cost.
- **Сетевые протоколы. Основы**: базовые термины; модель передачи данных TCP/IP; основы DNS, VPN.
- **HTTP/REST**: методы и коды состояния, идемпотентность; принципы REST, дизайн ресурсов/URI, versioning; CRUD API — фильтры/сортировка/пагинация (offset/keyset), валидация, единый формат ошибок; контракт OpenAPI и правила обратно-совместимых изменений (codegen — по процессу команды); надёжность — timeouts/retries/circuit breaker.
- **SOAP**: общие сведения.
- **Security**: аутентификация — Basic, JWT, основы OAuth2, сертификаты, CORS, основы шифрования.
- **Распределённые системы**: consistency, идемпотентность, ordering, саги/outbox.

---

## Шпаргалки

### 1. Структуры данных и алгоритмы

**Массив (array) vs список (slice)**
- Array — `var a [5]int` (или `[5]int{1,2,3,4,5}`): фиксированная длина, длина — часть типа (`[5]int` и `[10]int` — разные типы), значение копируется целиком при присваивании/передаче в функцию (value type).
- Slice — `var s []int`: динамический, "вид" поверх массива — тройка `{указатель на массив, len, cap}`. Присваивание/передача копирует только эту тройку (заголовок), а не данные — поэтому изменения через один slice видны через другой, если они смотрят на один и тот же underlying array.
- Доступ по индексу — O(1) у обоих. Вставка/удаление в середину — O(n) у обоих (сдвиг элементов), у array дополнительно ограничено фиксированной длиной.
- На практике массивы используют редко (разве что фиксированные буферы, хэши фиксированного размера типа `[32]byte`), slice — основная рабочая коллекция в Go.

```go
// array — тип включает длину, копируется по значению
a := [3]int{1, 2, 3}
b := a       // полная копия
b[0] = 100
fmt.Println(a[0]) // 1, a не изменился

// slice — заголовок {ptr, len, cap} над массивом
s := []int{1, 2, 3}
s2 := s      // копия заголовка, но тот же underlying array
s2[0] = 100
fmt.Println(s[0]) // 100, изменился и s

// append может как переиспользовать cap, так и выделить новый массив —
// после этого s и s2 "расходятся"
s3 := append(s, 4) // если cap исчерпан — новый array, s3 уже независим от s
```

**Хэш-таблица (map)**
- Принцип: hash(key) → индекс в массиве бакетов.
- Коллизии: chaining (список/дерево в бакете) или open addressing (probing). В Go map использует бакеты по 8 элементов + overflow-бакеты (chaining-подобно).
- Сложность: O(1) в среднем, O(n) в худшем (много коллизий).
- Load factor и rehashing: при превышении порога — увеличение количества бакетов и перераспределение.
- Итерация в Go **специально рандомизирована** (нельзя полагаться на порядок).

**Устройство map в Go (детали, часто спрашивают)**
- Runtime-структура — `hmap`: указатель на массив бакетов (`buckets`), количество элементов (`count`, отсюда `len(m)` — O(1)), лог2 числа бакетов (`B`), seed для хэш-функции (защита от hash-flooding атак).
- Каждый бакет (`bmap`) хранит до **8 пар ключ-значение** + массив из 8 байт **tophash** (старший байт хэша каждого ключа) — сначала сравнивается tophash (дёшево), и только при совпадении — сам ключ (дорого). Если в бакете больше 8 элементов — цепочка overflow-бакетов (аналог chaining).
- Load factor: при среднем количестве элементов на бакет > **6.5** запускается рост — количество бакетов удваивается.
- Рост инкрементальный (incremental growth): при росте не всё переносится сразу — эвакуация старых бакетов в новые происходит постепенно, по 1-2 бакета при каждой последующей записи/удалении, чтобы не давать один большой "stop the world" момент.
- Ключ должен быть **сравнимым** (comparable) — нельзя использовать slice, map, func как ключ (не компилируется).
- Нулевое значение map — `nil`: **чтение** из nil map безопасно (вернёт zero value), **запись** — паника (`assignment to entry in nil map`). Поэтому map всегда нужно инициализировать через `make` или литерал перед записью.
- map **не потокобезопасна**: конкурентные чтение+запись (или запись+запись) без синхронизации — падение рантайма (`fatal error: concurrent map writes`), а не просто гонка данных, которую можно было бы не заметить. Решения: `sync.Mutex`/`sync.RWMutex` поверх обычной map, либо `sync.Map` (оптимизирована под сценарий "пишут редко, читают часто").

```go
// nil map: чтение ок, запись — паника
var m map[string]int
v := m["x"]        // 0, ok — читать можно
// m["x"] = 1       // panic: assignment to entry in nil map

m = make(map[string]int) // теперь можно писать
m["x"] = 1

// len — O(1), не проход по всем элементам
n := len(m)

// безопасная работа с map из нескольких горутин
type SafeCounter struct {
    mu sync.Mutex
    m  map[string]int
}

func (c *SafeCounter) Inc(key string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.m[key]++
}

// упрощённая иллюстрация идеи tophash + overflow-бакетов
type bucket struct {
    tophash [8]uint8
    keys    [8]string
    values  [8]int
    overflow *bucket // если в бакете больше 8 элементов
}
```

**Множество (set)**
- В Go нет built-in типа — эмулируется `map[T]struct{}` (`struct{}` — 0 байт, экономия памяти против `map[T]bool`, хотя `map[T]bool` иногда выбирают ради читаемости — trade-off "память vs явность `if m[x] {}`").
- Все операции (add/remove/contains) наследуют сложность map — O(1) в среднем.
- Ключ, как и в map, должен быть comparable (нельзя `map[[]int]struct{}`).
- Стандартной библиотеки для set нет — union/intersection/difference пишутся вручную циклом по map (или generic-обёрткой в своих утилитах, с Go 1.21 отчасти закрывается пакетами `slices`/`maps`, но именно set-типа там всё равно нет).

```go
// базовые операции
set := make(map[string]struct{})

add := func(s map[string]struct{}, v string) { s[v] = struct{}{} }
remove := func(s map[string]struct{}, v string) { delete(s, v) }
contains := func(s map[string]struct{}, v string) bool {
    _, ok := s[v]
    return ok
}

add(set, "a")
add(set, "b")
fmt.Println(contains(set, "a")) // true
remove(set, "a")
fmt.Println(contains(set, "a")) // false

// union, intersection, difference — вручную
func union(a, b map[string]struct{}) map[string]struct{} {
    out := make(map[string]struct{}, len(a)+len(b))
    for k := range a {
        out[k] = struct{}{}
    }
    for k := range b {
        out[k] = struct{}{}
    }
    return out
}

func intersection(a, b map[string]struct{}) map[string]struct{} {
    out := make(map[string]struct{})
    for k := range a {
        if _, ok := b[k]; ok {
            out[k] = struct{}{}
        }
    }
    return out
}

// generic-вариант (Go 1.18+) — переиспользуемый Set[T] для любого comparable типа
type Set[T comparable] map[T]struct{}

func NewSet[T comparable](items ...T) Set[T] {
    s := make(Set[T], len(items))
    for _, it := range items {
        s[it] = struct{}{}
    }
    return s
}

func (s Set[T]) Add(v T)          { s[v] = struct{}{} }
func (s Set[T]) Contains(v T) bool { _, ok := s[v]; return ok }

ints := NewSet(1, 2, 3)
ints.Add(4)
fmt.Println(ints.Contains(3)) // true
```

**Очередь / стек / приоритетная очередь**
- Queue — FIFO (First In, First Out), Stack — LIFO (Last In, First Out).
- Deque (double-ended queue) — вставка/удаление с обоих концов.
- Priority queue — обычно на основе heap (`container/heap` в Go), extract-min/max за O(log n), в отличие от обычной queue/stack, где порядок извлечения — не по времени добавления, а по приоритету.
- Важный практический нюанс: naive `queue = queue[1:]` при dequeue из slice — O(1) amortized по времени, но **не освобождает память** под уже пройденные элементы (underlying array продолжает расти), из-за чего в долгоживущих очередях лучше использовать `container/list` (двусвязный список) или кольцевой буфер с переиспользованием.

```go
// Stack — на slice, самый простой и частый способ в Go
type Stack[T any] struct{ items []T }

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    v := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return v, true
}

// Queue — на container/list (двусвязный список), O(1) на Enqueue/Dequeue
// без утечки памяти, в отличие от slice-варианта
type Queue struct{ l *list.List }

func NewQueue() *Queue { return &Queue{l: list.New()} }

func (q *Queue) Enqueue(v int) { q.l.PushBack(v) }

func (q *Queue) Dequeue() (int, bool) {
    front := q.l.Front()
    if front == nil {
        return 0, false
    }
    q.l.Remove(front)
    return front.Value.(int), true
}

// Priority Queue — через container/heap: нужно реализовать heap.Interface
type Item struct {
    value    string
    priority int
}

type PriorityQueue []*Item

func (pq PriorityQueue) Len() int { return len(pq) }
func (pq PriorityQueue) Less(i, j int) bool { return pq[i].priority > pq[j].priority } // max-heap
func (pq PriorityQueue) Swap(i, j int)      { pq[i], pq[j] = pq[j], pq[i] }

func (pq *PriorityQueue) Push(x any) { *pq = append(*pq, x.(*Item)) }

func (pq *PriorityQueue) Pop() any {
    old := *pq
    n := len(old)
    item := old[n-1]
    *pq = old[:n-1]
    return item
}

// использование
pq := &PriorityQueue{}
heap.Init(pq)
heap.Push(pq, &Item{value: "task-low", priority: 1})
heap.Push(pq, &Item{value: "task-high", priority: 10})
top := heap.Pop(pq).(*Item) // {value: "task-high", priority: 10} — сначала самый приоритетный
```

**Деревья**

**BST (двоичное дерево поиска)**
- Инвариант: для любого узла всё в левом поддереве меньше его значения, всё в правом — больше.
- Поиск/вставка/удаление — O(log n) в среднем (высота дерева ~log n), но O(n) в худшем случае, если дерево **вырождается в список** (например, вставка уже отсортированной последовательности 1,2,3,4,5 подряд — каждый следующий элемент уходит только вправо).
- Именно поэтому в проде используют **самобалансирующиеся** деревья:
  - **AVL** — после каждой вставки/удаления проверяется баланс-фактор (разница высот поддеревьев) каждого узла, при отклонении >1 — поворот (rotation). Строгая балансировка → быстрее поиск/чтение, но чаще перестройки → чуть дороже запись.
  - **Red-Black tree** — более мягкие правила балансировки (через "цвет" узлов: красный/чёрный + набор инвариантов), в среднем меньше поворотов при вставке/удалении → быстрее запись, поиск чуть медленнее чем у AVL. Используется, например, в `std::map` (C++), `TreeMap` (Java).

```go
type TreeNode struct {
    Val         int
    Left, Right *TreeNode
}

func insert(n *TreeNode, val int) *TreeNode {
    if n == nil {
        return &TreeNode{Val: val}
    }
    if val < n.Val {
        n.Left = insert(n.Left, val)
    } else {
        n.Right = insert(n.Right, val)
    }
    return n
}

func search(n *TreeNode, val int) bool {
    if n == nil {
        return false
    }
    if n.Val == val {
        return true
    }
    if val < n.Val {
        return search(n.Left, val)
    }
    return search(n.Right, val)
}

// вырожденный случай: вставка отсортированных данных подряд даёт O(n) на поиск
degenerate := (*TreeNode)(nil)
for _, v := range []int{1, 2, 3, 4, 5} {
    degenerate = insert(degenerate, v) // каждый узел уходит только вправо — это уже список
}
```

**B-tree / B+-tree**
- В отличие от BST, узел хранит **несколько ключей** и имеет **много детей** (не 2, а десятки-сотни) — дерево получается низким и широким, а не высоким.
- Оптимизированы под блочное чтение с диска: один узел = одна страница диска, поэтому чтение узла — одна I/O операция, и малая высота дерева = мало I/O на поиск.
- B+-tree отличие: все значения хранятся только в листьях, внутренние узлы — только ключи-указатели для навигации, а листья ещё и связаны между собой в список — удобно для range-запросов (`WHERE x BETWEEN a AND b`, `ORDER BY`).
- Это основа B-tree-индексов в PostgreSQL/MySQL (индекс по умолчанию) — отсюда практический вывод: индекс эффективен для `=`, `<`, `>`, `BETWEEN`, `ORDER BY` по проиндексированной колонке, но не для произвольного `LIKE '%x%'`.

**Обходы деревьев**
- DFS-варианты (рекурсивно или через явный стек):
  - **in-order** (Left → Node → Right) — для BST даёт значения в **отсортированном порядке**.
  - **pre-order** (Node → Left → Right) — удобен для копирования/сериализации дерева (сначала родитель, потом дети).
  - **post-order** (Left → Right → Node) — удобен для удаления дерева (сначала дети, потом родитель — safe cleanup).
- **BFS** (обход по уровням) — не рекурсия, а очередь: кладём корень, на каждом шаге достаём узел, выводим, кладём его детей.

```go
func inorder(n *TreeNode, out *[]int) {
    if n == nil {
        return
    }
    inorder(n.Left, out)
    *out = append(*out, n.Val)
    inorder(n.Right, out)
}

func preorder(n *TreeNode, out *[]int) {
    if n == nil {
        return
    }
    *out = append(*out, n.Val)
    preorder(n.Left, out)
    preorder(n.Right, out)
}

func postorder(n *TreeNode, out *[]int) {
    if n == nil {
        return
    }
    postorder(n.Left, out)
    postorder(n.Right, out)
    *out = append(*out, n.Val)
}

// BFS по уровням через очередь (slice в роли queue)
func bfs(root *TreeNode) []int {
    var out []int
    queue := []*TreeNode{root}
    for len(queue) > 0 {
        n := queue[0]
        queue = queue[1:]
        if n == nil {
            continue
        }
        out = append(out, n.Val)
        queue = append(queue, n.Left, n.Right)
    }
    return out
}
```

**Куча (heap)**
- Не отсортированное дерево целиком — только один инвариант: **родитель ≤ каждого ребёнка** (min-heap) или **родитель ≥ каждого ребёнка** (max-heap). Порядок между "братьями"/поддеревьями не гарантирован — только вертикальный инвариант родитель-ребёнок.
- Хранится **не через указатели**, а компактно в массиве: для узла с индексом `i` — родитель `(i-1)/2`, левый ребёнок `2i+1`, правый ребёнок `2i+2`. Это compact binary tree (полное дерево, заполненное по уровням слева направо) — отсюда представление массивом без дыр.
- Вставка — добавить в конец массива и "просеять вверх" (sift up) пока не восстановится инвариант — O(log n).
- Extract-min/max — взять корень (индекс 0), переставить на его место последний элемент массива, "просеять вниз" (sift down) — O(log n).
- Применение: priority queue (`container/heap`), heapsort, поиск k-го наименьшего/наибольшего элемента без полной сортировки (O(n log k) через heap размера k).

```go
// min-heap на массиве — вставка (sift up)
func siftUp(h []int, i int) {
    for i > 0 {
        parent := (i - 1) / 2
        if h[parent] <= h[i] {
            break
        }
        h[parent], h[i] = h[i], h[parent]
        i = parent
    }
}

func push(h []int, val int) []int {
    h = append(h, val)
    siftUp(h, len(h)-1)
    return h
}

// extract-min (sift down)
func siftDown(h []int, i int) {
    n := len(h)
    for {
        left, right := 2*i+1, 2*i+2
        smallest := i
        if left < n && h[left] < h[smallest] {
            smallest = left
        }
        if right < n && h[right] < h[smallest] {
            smallest = right
        }
        if smallest == i {
            break
        }
        h[i], h[smallest] = h[smallest], h[i]
        i = smallest
    }
}

func popMin(h []int) (int, []int) {
    min := h[0]
    last := len(h) - 1
    h[0] = h[last]
    h = h[:last]
    siftDown(h, 0)
    return min, h
}
```

**Сортировки**
| Алгоритм | Средняя | Худшая | Память | Стабильна |
|---|---|---|---|---|
| Quicksort | O(n log n) | O(n²) | O(log n) | нет |
| Merge sort | O(n log n) | O(n log n) | O(n) | да |
| Heapsort | O(n log n) | O(n log n) | O(1) | нет |
| Insertion sort | O(n²) | O(n²) | O(1) | да (хорош на почти отсортированных/малых массивах) |

**Что значит "стабильна" и почему это важно**
- Стабильная сортировка сохраняет относительный порядок элементов с **равными ключами**.
- Пример: сортируем список сотрудников по отделу (`department`). Если до этого список уже был отсортирован по имени, стабильная сортировка сохранит имена отсортированными **внутри каждого отдела**; нестабильная — может их перемешать. Это частый паттерн "сортировка в несколько проходов по разным полям".

**Quicksort** — идея: выбрать pivot, разбить массив на "меньше pivot" / "больше pivot" (partition), рекурсивно отсортировать обе части.
- Средний случай O(n log n) — если pivot каждый раз делит массив примерно пополам.
- Худший случай O(n²) — если pivot каждый раз оказывается минимумом/максимумом (например, наивный выбор "первый элемент" на уже отсортированном массиве) → partition вырождается в "минус один элемент за проход".
- In-place (сортирует в том же массиве), но не стабилен — при перестановках равные элементы могут поменяться местами.

```go
func quicksort(a []int) {
    if len(a) < 2 {
        return
    }
    pivot := a[len(a)/2]
    left, right := 0, len(a)-1
    for left <= right {
        for a[left] < pivot {
            left++
        }
        for a[right] > pivot {
            right--
        }
        if left <= right {
            a[left], a[right] = a[right], a[left]
            left++
            right--
        }
    }
    quicksort(a[:right+1])
    quicksort(a[left:])
}
```

**Merge sort** — идея: разделить массив пополам рекурсивно до единичных элементов, затем слить (merge) отсортированные половины обратно.
- Всегда O(n log n), даже в худшем случае — детерминированное разбиение пополам, нет зависимости от входных данных.
- Требует O(n) дополнительной памяти под слияние — не in-place.
- Стабилен (при слиянии равные элементы берутся сначала из левой половины) — поэтому `sort.SliceStable` в Go использует merge-подобный алгоритм (на практике — insertion sort для маленьких кусков + merge, что типично для практичных реализаций stable sort).

```go
func mergesort(a []int) []int {
    if len(a) < 2 {
        return a
    }
    mid := len(a) / 2
    left := mergesort(a[:mid])
    right := mergesort(a[mid:])
    return merge(left, right)
}

func merge(left, right []int) []int {
    result := make([]int, 0, len(left)+len(right))
    i, j := 0, 0
    for i < len(left) && j < len(right) {
        if left[i] <= right[j] { // "<=" а не "<" — обеспечивает стабильность
            result = append(result, left[i])
            i++
        } else {
            result = append(result, right[j])
            j++
        }
    }
    result = append(result, left[i:]...)
    result = append(result, right[j:]...)
    return result
}
```

**Insertion sort** — идея: идти по массиву слева направо, каждый новый элемент "вставлять" в уже отсортированную левую часть, сдвигая большие элементы вправо.
- O(n²) в среднем/худшем, но **O(n) на почти отсортированных данных** (мало сдвигов) — поэтому это не "плохой" алгоритм, а нишевый: используется как fallback для маленьких подмассивов внутри quicksort/introsort (на 10-20 элементах накладные расходы рекурсии quicksort больше, чем просто вставками пройтись).
- In-place, O(1) память, стабилен.

```go
func insertionSort(a []int) {
    for i := 1; i < len(a); i++ {
        key := a[i]
        j := i - 1
        for j >= 0 && a[j] > key {
            a[j+1] = a[j]
            j--
        }
        a[j+1] = key
    }
}
```

**Сортировка в Go на практике**
- `sort.Slice(s, less)` / `sort.Sort(...)` — реализация **introsort**: начинает с quicksort, если рекурсия уходит слишком глубоко (риск O(n²)) — переключается на heapsort (гарантирует O(n log n)), а на маленьких подмассивах — на insertion sort. Быстро, но **не стабильна**.
- `sort.SliceStable` — стабильная версия (медленнее из-за merge-подобного подхода), нужна, когда важно сохранить относительный порядок равных элементов (например, "сортируем уже отсортированный по дате список ещё и по статусу").
- С Go 1.21 есть generic-пакет `slices` (`slices.Sort`, `slices.SortFunc`, `slices.SortStableFunc`) — то же самое, но без reflection и с типобезопасностью.

```go
type Employee struct {
    Name string
    Dept string
}

employees := []Employee{{"Bob", "IT"}, {"Alice", "HR"}, {"Carl", "IT"}}

// нестабильно: порядок Bob/Carl внутри "IT" не гарантирован
sort.Slice(employees, func(i, j int) bool { return employees[i].Dept < employees[j].Dept })

// стабильно: если employees уже был отсортирован по Name,
// то порядок имён внутри каждого Dept сохранится
sort.SliceStable(employees, func(i, j int) bool { return employees[i].Dept < employees[j].Dept })
```

**Сложность алгоритмов**

**Big O / Ω / Θ — что именно они описывают**
- Это про то, как растёт время (или память) работы алгоритма при росте размера входных данных `n`, а не про секунды на конкретном железе.
- **O(f(n))** — верхняя граница ("не хуже, чем"): алгоритм работает **не медленнее**, чем `f(n)` при больших `n`. Обычно на собеседовании под "сложность алгоритма" имеют в виду именно это, причём чаще всего — **худший случай**.
- **Ω(f(n))** — нижняя граница ("не быстрее, чем"): алгоритм требует как минимум `f(n)`.
- **Θ(f(n))** — точная граница: одновременно и O(f(n)), и Ω(f(n)) — "растёт ровно как f(n)".
- На практике O и Θ часто используют как синонимы (когда верхняя и нижняя оценка совпадают, что для большинства стандартных алгоритмов так и есть).

**Основные классы сложности** (от лучшего к худшему), с типичными примерами:
| Сложность | Название | Пример |
|---|---|---|
| O(1) | константная | доступ к элементу slice по индексу, чтение из map (в среднем) |
| O(log n) | логарифмическая | бинарный поиск, поиск/вставка в сбалансированное дерево |
| O(n) | линейная | линейный проход по slice, поиск максимума |
| O(n log n) | линейно-логарифмическая | эффективные сортировки (merge/heap/quicksort в среднем) |
| O(n²) | квадратичная | вложенные циклы (например, наивная проверка всех пар), insertion/bubble sort |
| O(2ⁿ) | экспоненциальная | полный перебор всех подмножеств (brute-force рекурсия без мемоизации) |
| O(n!) | факториальная | перебор всех перестановок (например, наивное решение задачи коммивояжёра) |

```go
// O(1) — не зависит от размера входа
func first(a []int) int { return a[0] }

// O(n) — один проход
func max(a []int) int {
    m := a[0]
    for _, v := range a { // n итераций
        if v > m {
            m = v
        }
    }
    return m
}

// O(n²) — вложенные циклы по одному и тому же n
func hasDuplicateNaive(a []int) bool {
    for i := range a {
        for j := range a { // для каждого i — снова n итераций
            if i != j && a[i] == a[j] {
                return true
            }
        }
    }
    return false
}

// та же задача за O(n) — trade-off "время vs память" через map
func hasDuplicate(a []int) bool {
    seen := make(map[int]struct{}, len(a))
    for _, v := range a {
        if _, ok := seen[v]; ok {
            return true
        }
        seen[v] = struct{}{}
    }
    return false
}
```

**Amortized complexity (амортизированная сложность)**
- Оценка "в среднем на операцию", если считать не одну операцию изолированно, а всю последовательность из N операций целиком — даже если отдельные операции внутри серии дорогие, но случаются редко.
- Классика — `append` у slice: при нехватке `cap` Go выделяет **новый** массив большего размера (обычно рост ×2 для небольших slice, позже — более консервативный множитель ~1.25) и копирует туда старые элементы — это одна дорогая O(n) операция. Но поскольку удвоение происходит всё реже по мере роста, суммарная стоимость N вызовов `append` — O(N), то есть O(1) **в среднем на один append**, хотя не каждый конкретный вызов равен O(1).

```go
s := make([]int, 0)
for i := 0; i < 1000; i++ {
    s = append(s, i)
    // отдельные append, где происходит реаллокация (cap исчерпан) — O(n) в этот момент,
    // но таких реаллокаций за N=1000 вызовов — только ~log2(1000)≈10 раз,
    // остальные append — просто запись в существующий cap, O(1)
    // итог: 1000 append суммарно ~O(n), то есть O(1) amortized на каждый
}

// если размер известен заранее — можно вообще убрать амортизацию,
// выделив cap сразу (0 реаллокаций вместо ~10)
s2 := make([]int, 0, 1000)
```

**Приёмы снижения сложности**
- **Бинарный поиск** — O(log n), но работает **только на отсортированных данных**; попытка применить его к неотсортированному массиву — частая ошибка на собеседовании.
- **Два указателя (two pointers)** — вместо вложенного цикла (O(n²)) идём двумя индексами навстречу друг другу или в одном направлении, обрабатывая каждый элемент не более пары раз (O(n)). Классика — поиск пары с заданной суммой в отсортированном массиве.
- **Скользящее окно (sliding window)** — вариант two pointers для подотрезков: окно `[left, right]` расширяется/сужается по мере прохода, без пересчёта всей суммы с нуля на каждом шаге.

```go
// без sliding window: O(n*k) — для каждого i заново суммируем k элементов
func maxSubArraySumNaive(a []int, k int) int {
    best := 0
    for i := 0; i+k <= len(a); i++ {
        sum := 0
        for j := i; j < i+k; j++ {
            sum += a[j]
        }
        if sum > best {
            best = sum
        }
    }
    return best
}

// со sliding window: O(n) — при сдвиге окна вычитаем ушедший элемент,
// прибавляем новый, вместо пересчёта суммы окна с нуля
func maxSubArraySum(a []int, k int) int {
    windowSum := 0
    for i := 0; i < k; i++ {
        windowSum += a[i]
    }
    best := windowSum
    for i := k; i < len(a); i++ {
        windowSum += a[i] - a[i-k] // O(1) обновление вместо пересчёта O(k)
        if windowSum > best {
            best = windowSum
        }
    }
    return best
}
```

---

### 2. Парадигмы и архитектура

**Императивная vs декларативная**
- **Императивная** — программа описывает **последовательность шагов**, как именно достичь результата (циклы, условия, явные мутации состояния). Go — императивный язык: даже "красиво" написанный код — это явные инструкции "сделай так, потом так".
- **Декларативная** — программа описывает **желаемый результат/состояние**, а "как это получить" делегируется исполнителю (движку SQL, браузеру, Kubernetes-контроллеру). Меньше контроля над деталями исполнения, но меньше кода и меньше пространства для ошибок в "как".
- Это не взаимоисключающие категории конкретного языка, а скорее стиль конкретного кода/инструмента — можно писать декларативно и внутри императивного языка (например, `sort.Slice` описывает "что" значит "меньше", а не "как" сортировать).

**Пример: одна и та же задача императивно и декларативно**

Задача: получить сумму чётных чисел из таблицы/списка.

```go
// императивно (Go): явно расписываем ЦИКЛ — как именно перебрать и накопить сумму
func sumEven(nums []int) int {
    sum := 0
    for _, n := range nums {
        if n%2 == 0 {
            sum += n
        }
    }
    return sum
}
```

```sql
-- декларативно (SQL): описываем ЧТО хотим получить,
-- а как именно это вычислить (индекс? full scan? порядок?) — решает планировщик БД
SELECT SUM(value) FROM numbers WHERE value % 2 = 0;
```

**Пример из инфраструктуры** (особенно актуально с учётом K8s/Terraform из раздела "Инфраструктура"):

```bash
# императивный подход — пошаговые команды "как создать инфраструктуру"
docker run -d --name web -p 8080:80 nginx
docker run -d --name db -p 5432:5432 postgres
# если что-то упало посередине — непонятно, в каком состоянии система,
# нужно вручную разбираться, что уже создано, а что нет
```

```yaml
# декларативный подход — описываем ЖЕЛАЕМОЕ СОСТОЯНИЕ (K8s manifest),
# а kube-controller-manager сам разбирается, что создать/обновить/удалить,
# чтобы текущее состояние стало таким
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: web
          image: nginx
```

**Практический вывод**
- Императивный код проще отлаживать пошагово (breakpoint на каждой строке), но легче накосячить в порядке действий и забыть edge case (например, откат при частичном сбое).
- Декларативный подход даёт **идемпотентность "из коробки"** (применить манифест повторно — безопасно, система просто сходится к тому же состоянию — reconciliation, тот же принцип, что и в GitOps) и меньше кода, но меньше контроля над тем, "как именно" это будет выполнено — приходится доверять исполнителю (query planner, K8s controller).
- В Go даже DSL-подобные декларативные библиотеки (например, конфигурация через structs с тегами, functional options) под капотом всё равно **выполняются императивно** — это просто более удобный способ *описать* данные/поведение, а не смена парадигмы исполнения языка.

**ООП в Go**
- Нет классов и наследования — есть struct + методы + embedding (композиция) + неявные интерфейсы.
- Интерфейс реализуется автоматически, если у типа есть нужные методы (duck typing на уровне компиляции).
- Инкапсуляция — через регистр первой буквы идентификатора (экспорт) и границы пакета, а не `private/public`.

**Struct + методы вместо классов**
- Методы — это функции с явным receiver'ом, синтаксически не привязаны к телу struct (могут быть объявлены в любом файле того же пакета).
- Value receiver `(t T)` — метод получает **копию**, изменения внутри метода не видны вызывающему. Pointer receiver `(t *T)` — метод работает с оригиналом, может его мутировать; также дешевле для больших struct (не копирует всю структуру).
- Правило на практике: если хотя бы один метод типа требует pointer receiver — обычно делают **все** методы pointer receiver, для консистентности набора методов (method set).

```go
type Counter struct{ n int }

func (c Counter) IncByValue()  { c.n++ } // изменение копии — снаружи не видно
func (c *Counter) IncByPointer() { c.n++ } // изменяет оригинал

c := Counter{}
c.IncByValue()
fmt.Println(c.n) // 0
c.IncByPointer() // Go сам берёт &c — синтаксический сахар
fmt.Println(c.n) // 1
```

**Embedding — композиция, а не наследование**
- Встраивание struct/интерфейса без имени поля "поднимает" (promote) его методы на уровень внешнего типа — выглядит похоже на наследование, но это **не полиморфизм**: нет виртуальных вызовов, метод резолвится статически на этапе компиляции.
- Ключевое отличие от классического наследования: если embedded-тип вызывает свой метод изнутри себя, он вызовет **свою** версию, а не переопределённую во внешнем типе (нет "virtual dispatch" — это частая ловушка тех, кто ждёт поведения как в Java/C++).

```go
type Animal struct{ Name string }

func (a Animal) Describe() string { return "Animal: " + a.Name }
func (a Animal) Speak() string    { return a.Describe() + " makes a sound" }

type Dog struct {
    Animal // embedding — методы Animal "продвигаются" на Dog
}

func (d Dog) Describe() string { return "Dog: " + d.Name } // "переопределение" на уровне Dog

d := Dog{Animal{Name: "Rex"}}
fmt.Println(d.Describe()) // "Dog: Rex" — вызван метод Dog
fmt.Println(d.Speak())    // "Animal: Rex makes a sound" — НЕ "Dog: Rex...",
// потому что Speak определён на Animal и внутри себя вызывает Animal.Describe,
// а не "виртуально" Dog.Describe — в этом и разница с наследованием в классическом ООП
```

**Интерфейсы — неявная реализация (structural typing / duck typing)**
- Не нужно явно писать `implements` — если у типа есть все методы, объявленные в интерфейсе, он ему **автоматически** соответствует, причём это проверяется на этапе компиляции (в отличие от рантайм duck typing в Python).
- Отсюда идиома — маленькие интерфейсы, определённые **на стороне потребителя**, а не производителя (interface лежит рядом с кодом, который его использует, не рядом с реализацией).

```go
type Notifier interface {
    Notify(msg string) error
}

type EmailSender struct{ /* ... */ }

func (e EmailSender) Notify(msg string) error {
    fmt.Println("email:", msg)
    return nil
}

// EmailSender нигде явно не пишет "implements Notifier" —
// но её можно передать туда, где ожидается Notifier
func Alert(n Notifier, msg string) { n.Notify(msg) }

Alert(EmailSender{}, "service is down")
```

**Инкапсуляция — через пакеты, а не модификаторы доступа**
- Заглавная буква идентификатора (`User`, `Notify`) — экспортируется за пределы пакета; строчная (`user`, `notify`) — видна только внутри пакета.
- Нет отдельных `private`/`protected`/`public` — граница видимости всегда пакет целиком, а не struct. Поле может быть неэкспортируемым, но доступным всем файлам того же пакета, даже вне struct-методов.

```go
package account

type Account struct {
    Owner   string // экспортируется — видно снаружи пакета
    balance int    // неэкспортируется — доступ только через методы пакета account
}

func (a *Account) Balance() int { return a.balance } // "геттер" — просто обычный метод
```

**Полиморфизм — через интерфейсы + dependency injection**
- Вместо переопределения методов в иерархии классов — разные реализации одного интерфейса подставляются через параметр/поле (обычно передаются в конструктор `New...`).

```go
type Storage interface {
    Save(key string, data []byte) error
}

type Service struct {
    storage Storage // зависимость от интерфейса, не от конкретной БД
}

func NewService(s Storage) *Service { return &Service{storage: s} }

// в проде — S3Storage, в тестах — MockStorage/InMemoryStorage —
// Service не меняется вообще, это и есть полиморфизм на практике в Go
```

**Чем ООП в Go принципиально отличается от классического (Java/C++/Python)**
- Нет наследования классов — только композиция (embedding) + интерфейсы.
- Нет перегрузки методов (overloading) — нельзя иметь два метода с одинаковым именем и разной сигнатурой в одном типе; вместо этого — разные имена (`NewFromString`, `NewFromBytes`) или вариативные параметры.
- Нет `this`/`super` — явный receiver с любым именем (`func (s *Service) ...`), и нет специального синтаксиса "вызвать родительский метод" (при embedding можно явно написать `d.Animal.Describe()`).
- Нет конструкторов как отдельной языковой конструкции — соглашение сообщества: обычная функция `New...()`, возвращающая инициализированное значение/указатель.
- Как следствие — не бывает "хрупкой иерархии наследования" (fragile base class problem), которая часто встречается в классическом ООП при глубоких deep inheritance chains.

**SOLID на практике в Go**
- **S**ingle Responsibility — один пакет/структура отвечает за одну причину изменений.
- **O**pen/Closed — расширение через интерфейсы и композицию, а не правку существующего кода.
- **L**iskov Substitution — любая реализация интерфейса должна быть взаимозаменяема без нарушения контракта.
- **I**nterface Segregation — маленькие интерфейсы (`io.Reader`, а не "God interface"), в Go это идиоматично по умолчанию.
- **D**ependency Inversion — зависимость от интерфейса, а не от конкретной реализации; внедрение зависимостей через конструктор (`New...(dep Interface)`).

**S — Single Responsibility**: у типа/функции должна быть одна причина для изменения. Смешение бизнес-логики, работы с БД и HTTP-транспорта в одном месте — типичное нарушение.

```go
// плохо: OrderService одновременно считает бизнес-логику, пишет в БД и логирует —
// три разные причины менять этот код (изменилась схема БД / изменилась логика / изменился формат лога)
type OrderService struct{ db *sql.DB }

func (s *OrderService) PlaceOrder(o Order) error {
    total := o.Price * float64(o.Qty) // бизнес-логика
    _, err := s.db.Exec("INSERT INTO orders(...) VALUES(...)", o.ID, total) // доступ к данным
    log.Printf("order placed: %v", o.ID) // логирование
    return err
}

// хорошо: каждая обязанность — в своём типе, OrderService их только оркестрирует
type OrderRepository interface{ Save(Order) error }
type PricingCalculator struct{}

func (PricingCalculator) Total(o Order) float64 { return o.Price * float64(o.Qty) }

type OrderService struct {
    repo   OrderRepository
    pricer PricingCalculator
    logger *slog.Logger
}

func (s *OrderService) PlaceOrder(o Order) error {
    o.Total = s.pricer.Total(o)
    if err := s.repo.Save(o); err != nil {
        return err
    }
    s.logger.Info("order placed", "id", o.ID)
    return nil
}
```

**O — Open/Closed**: добавление нового поведения не должно требовать правки существующего проверенного кода — расширяем через новую реализацию интерфейса.

```go
// плохо: под каждый новый способ оплаты — новый case, метод растёт бесконечно
func Pay(method string, amount float64) error {
    switch method {
    case "card":
        return payByCard(amount)
    case "paypal":
        return payByPaypal(amount)
    // добавили crypto — снова лезем править эту функцию
    }
    return errors.New("unknown method")
}

// хорошо: новый способ оплаты = новая реализация интерфейса, Pay не меняется
type PaymentMethod interface{ Pay(amount float64) error }

type CardPayment struct{}
func (CardPayment) Pay(amount float64) error { /* ... */ return nil }

type CryptoPayment struct{} // добавили новый метод — ни строчки в старом коде не поменяли
func (CryptoPayment) Pay(amount float64) error { /* ... */ return nil }

func Checkout(m PaymentMethod, amount float64) error { return m.Pay(amount) }
```

**L — Liskov Substitution**: любая реализация интерфейса должна быть взаимозаменяема без сюрпризов для вызывающего кода — не должна ужесточать предусловия или нарушать ожидаемое поведение контракта.

```go
type Storage interface {
    Save(key string, data []byte) error
}

// нарушение LSP: эта реализация тихо меняет контракт — вызывающий код,
// написанный для Storage, сломается неочевидным образом just для ReadOnlyStorage
type ReadOnlyStorage struct{}

func (ReadOnlyStorage) Save(key string, data []byte) error {
    return errors.New("not supported") // выглядит как Storage, но не может делать то, что обещает интерфейс
}

// правильно: если тип принципиально не может сохранять — он не должен
// заявлять реализацию Storage; для него — отдельный, более узкий интерфейс
type Reader interface{ Load(key string) ([]byte, error) }
```

**I — Interface Segregation**: лучше несколько маленьких интерфейсов под конкретные нужды потребителя, чем один большой "на все случаи" — реализациям не нужно тащить лишние методы, которые им не подходят.

```go
// плохо: "толстый" интерфейс — заставляет любую реализацию поддерживать всё сразу,
// даже если конкретному потребителю нужен только один метод
type FileHandler interface {
    Read(name string) ([]byte, error)
    Write(name string, data []byte) error
    Delete(name string) error
    Compress(name string) error
}

// хорошо: маленькие интерфейсы под конкретную потребность,
// как io.Reader/io.Writer в стандартной библиотеке
type Reader interface{ Read(name string) ([]byte, error) }
type Writer interface{ Write(name string, data []byte) error }

// функции, которым нужно только читать — принимают только Reader,
// им не важно, умеет ли реализация ещё и удалять/сжимать
func LoadConfig(r Reader) ([]byte, error) { return r.Read("config.yaml") }
```

**D — Dependency Inversion**: модули верхнего уровня (бизнес-логика) не должны зависеть от модулей нижнего уровня (конкретная БД/HTTP-клиент) — оба должны зависеть от абстракции (интерфейса), причём интерфейс обычно объявляется рядом с потребителем.

```go
// плохо: UserService напрямую зависит от конкретной реализации (postgres) —
// нельзя подменить в тестах, нельзя сменить БД без правки UserService
type UserService struct{ db *postgres.Client }

// хорошо: UserService зависит от абстракции, конкретная реализация
// подставляется снаружи (в main / composition root)
type UserRepository interface {
    FindByID(id string) (User, error)
}

type UserService struct{ repo UserRepository }

func NewUserService(repo UserRepository) *UserService { return &UserService{repo: repo} }

// в main.go — composition root:
// svc := NewUserService(postgres.NewUserRepo(db))
// в тестах:
// svc := NewUserService(&mockUserRepo{})
```

**Clean code**

**Говорящие имена**
- Имя должно отвечать на вопрос "что это" без необходимости читать реализацию или комментарий рядом. Не экономить на длине имени ради "краткости" — экономить нужно на количестве сущностей, а не на буквах в их именах.
- В Go есть нюанс: короткие имена (`i`, `err`, `ok`, `r`, `w`) — идиоматичны в **маленькой, локальной** области видимости (цикл на 2 строки, стандартный `if err != nil`), но не годятся для чего-то, живущего в широкой области видимости пакета.

```go
// плохо: неясно что за d и что значит true/false
func check(d int) bool { return d > 30 }

// хорошо: имя раскрывает смысл без похода к реализации
func isOrderOverdue(daysSincePlaced int) bool { return daysSincePlaced > 30 }
```

**Маленькие функции с одной обязанностью**
- Если функцию сложно назвать одним понятным глаголом ("делает X"), а не "делает X, потом Y, а ещё заодно Z" — это сигнал разбить её.
- Маленькая функция дешевле тестировать в изоляции и проще читать сверху вниз, не держа в голове весь контекст сразу.

```go
// плохо: одна функция валидирует, считает, сохраняет и уведомляет —
// четыре причины для изменения в одном месте
func ProcessOrder(o Order) error {
    if o.Qty <= 0 {
        return errors.New("invalid qty")
    }
    total := o.Price * float64(o.Qty)
    if err := db.Save(o.ID, total); err != nil {
        return err
    }
    return sendEmail(o.CustomerEmail, "order placed")
}

// хорошо: каждая функция — один понятный шаг, ProcessOrder читается как оглавление
func ProcessOrder(o Order) error {
    if err := validate(o); err != nil {
        return err
    }
    total := calculateTotal(o)
    if err := saveOrder(o.ID, total); err != nil {
        return err
    }
    return notifyCustomer(o.CustomerEmail)
}
```

**Guard clauses вместо вложенных if — снижение когнитивной сложности**
- Ранний `return` на невалидном/граничном случае убирает уровень вложенности и держит "счастливый путь" (happy path) на одном уровне отступа — читается линейно, а не как дерево условий.

```go
// плохо: логика "утоплена" внутри трёх уровней вложенности
func Withdraw(acc *Account, amount float64) error {
    if acc != nil {
        if amount > 0 {
            if acc.Balance >= amount {
                acc.Balance -= amount
                return nil
            } else {
                return errors.New("insufficient funds")
            }
        } else {
            return errors.New("invalid amount")
        }
    } else {
        return errors.New("account is nil")
    }
}

// хорошо: guard clauses в начале, happy path — на верхнем уровне без вложенности
func Withdraw(acc *Account, amount float64) error {
    if acc == nil {
        return errors.New("account is nil")
    }
    if amount <= 0 {
        return errors.New("invalid amount")
    }
    if acc.Balance < amount {
        return errors.New("insufficient funds")
    }
    acc.Balance -= amount
    return nil
}
```

**Отсутствие преждевременных абстракций**
- Не добавлять интерфейс/слой/generic-обёртку "на будущее", если сейчас есть только один вариант реализации и нет конкретного второго на горизонте — это лишний уровень косвенности, который придётся читать и поддерживать без реальной выгоды (см. также YAGNI — "you aren't gonna need it").
- Практическое правило в Go-сообществе: **"accept interfaces, return structs"** — интерфейс заводится там, где он реально нужен потребителю (для подмены в тестах, для нескольких реализаций), а не заранее у каждого типа "на всякий случай".

```go
// преждевременно: интерфейс с единственной реализацией и без реальной причины
// его иметь — просто лишний уровень непрямого вызова
type Greeter interface{ Greet() string }
type EnglishGreeter struct{}
func (EnglishGreeter) Greet() string { return "Hello" }

// достаточно, пока нет второй реализации/потребности подменять в тестах:
func Greet() string { return "Hello" }
```

**Минимизация побочных эффектов**
- Функция, по возможности, должна либо возвращать результат (чистая функция), либо явно менять состояние — но не два в одном тихо. Скрытые побочные эффекты (мутация глобального состояния, запись в чужой указатель "между делом") — частый источник багов, которые сложно локализовать.

```go
// плохо: функция называется "Total" (звучит как чистое вычисление),
// но втихую мутирует входной slice — неожиданный побочный эффект для вызывающего
func Total(items []Item) float64 {
    sort.Slice(items, func(i, j int) bool { return items[i].Price < items[j].Price }) // сюрприз
    sum := 0.0
    for _, it := range items {
        sum += it.Price
    }
    return sum
}

// хорошо: явно чистая функция — не трогает вход, только считает и возвращает
func Total(items []Item) float64 {
    sum := 0.0
    for _, it := range items {
        sum += it.Price
    }
    return sum
}
```

**Про комментарии**
- Хороший код объясняет "что" через имена, не через комментарии рядом ("// increment i" над `i++` — шум).
- Комментарий оправдан, когда объясняет "почему", а не "что": неочевидное бизнес-ограничение, обход конкретного бага, причина неидиоматичного решения — то, что не восстановить, просто глядя на код.

```go
// плохо — пересказывает то, что и так видно из кода
// increment retry count
retries++

// хорошо — объясняет неочевидную причину, которую иначе не узнать
// ретраим до 5 раз: внешний API отдаёт 429 пачками при пиковой нагрузке,
// но обычно отпускает после третьей попытки (см. инцидент INC-482)
retries++
```

**Базовые паттерны**
- **Strategy** — интерфейс с несколькими взаимозаменяемыми реализациями алгоритма (например, разные способы расчёта скидки).
- **Adapter** — обёртка, приводящая несовместимый интерфейс к нужному.
- **Decorator** — оборачивание объекта для добавления поведения без изменения кода; в Go это **middleware** (`func(http.Handler) http.Handler`).
- **Repository** — абстракция доступа к данным (скрывает БД за интерфейсом).
- **Service** — слой бизнес-логики, использующий Repository, не знающий деталей хранения.

**Strategy** — заменить `switch`/цепочку `if` на набор взаимозаменяемых реализаций одного интерфейса, выбираемых в рантайме. Это по сути тот же приём, что и в примере с Open/Closed выше (`PaymentMethod`) — Strategy обычно и есть конкретный механизм, которым достигается Open/Closed.

```go
type DiscountStrategy interface {
    Apply(price float64) float64
}

type NoDiscount struct{}
func (NoDiscount) Apply(price float64) float64 { return price }

type PercentDiscount struct{ Percent float64 }
func (d PercentDiscount) Apply(price float64) float64 { return price * (1 - d.Percent/100) }

type BlackFridayDiscount struct{}
func (BlackFridayDiscount) Apply(price float64) float64 { return price * 0.5 }

func Checkout(price float64, strategy DiscountStrategy) float64 {
    return strategy.Apply(price)
}

Checkout(1000, PercentDiscount{Percent: 10}) // 900
Checkout(1000, BlackFridayDiscount{})        // 500
```

**Adapter** — привести чужой/несовместимый интерфейс (обычно внешнюю библиотеку или legacy-код) к тому, который ожидает остальной код, не переписывая ни ту, ни другую сторону.

```go
// внутренний интерфейс, которым пользуется весь наш код
type PaymentGateway interface {
    Charge(amountCents int64, currency string) error
}

// внешняя SDK-библиотека со своей, несовместимой сигнатурой
type LegacyStripeClient struct{}
func (c LegacyStripeClient) ChargeInDollars(amount float64) (string, error) { return "tx_123", nil }

// adapter приводит LegacyStripeClient к нашему PaymentGateway
type StripeAdapter struct{ client LegacyStripeClient }

func (a StripeAdapter) Charge(amountCents int64, currency string) error {
    _, err := a.client.ChargeInDollars(float64(amountCents) / 100) // конвертация формата
    return err
}

// остальной код работает с PaymentGateway и не знает про LegacyStripeClient вообще
var gw PaymentGateway = StripeAdapter{client: LegacyStripeClient{}}
gw.Charge(1999, "USD")
```

**Decorator (middleware в Go)** — обернуть объект/функцию в другую функцию с той же сигнатурой, добавляющую поведение до/после вызова оригинала, без изменения его кода. Декораторы можно комбинировать цепочкой.

```go
func LoggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r) // вызов "обёрнутого" обработчика
        log.Printf("%s %s took %v", r.Method, r.URL.Path, time.Since(start))
    })
}

func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("Authorization") == "" {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return
        }
        next.ServeHTTP(w, r)
    })
}

var handler http.Handler = http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("ok"))
})

// каждый вызов оборачивает предыдущий — Logging(Auth(handler))
handler = AuthMiddleware(handler)
handler = LoggingMiddleware(handler)
```

**Repository** — прячет детали доступа к хранилищу (SQL-запросы, конкретная БД, кэш) за интерфейсом, чтобы бизнес-логика не знала, откуда данные берутся физически.

```go
type UserRepository interface {
    FindByID(ctx context.Context, id string) (User, error)
    Save(ctx context.Context, u User) error
}

type PostgresUserRepo struct{ db *sql.DB }

func (r PostgresUserRepo) FindByID(ctx context.Context, id string) (User, error) {
    var u User
    err := r.db.QueryRowContext(ctx, "SELECT id, name FROM users WHERE id = $1", id).
        Scan(&u.ID, &u.Name)
    return u, err
}

func (r PostgresUserRepo) Save(ctx context.Context, u User) error {
    _, err := r.db.ExecContext(ctx, "INSERT INTO users(id, name) VALUES ($1, $2)", u.ID, u.Name)
    return err
}
```

**Service** — слой бизнес-логики поверх Repository: знает **правила** (валидация, расчёты, оркестрация нескольких репозиториев), но не знает **как именно** данные физически хранятся.

```go
type UserService struct {
    repo UserRepository
}

func NewUserService(repo UserRepository) *UserService { return &UserService{repo: repo} }

func (s *UserService) Register(ctx context.Context, name string) (User, error) {
    if name == "" {
        return User{}, errors.New("name is required") // бизнес-правило, не знание про SQL
    }
    u := User{ID: uuid.NewString(), Name: name}
    if err := s.repo.Save(ctx, u); err != nil {
        return User{}, err
    }
    return u, nil
}

// в тестах подменяем repo на in-memory реализацию — UserService не меняется вообще,
// это и есть практическая ценность связки Repository+Service
```

**Clean / Hexagonal Architecture**
- Домен (бизнес-логика) в центре, не зависит ни от чего.
- Ports (интерфейсы) + Adapters (конкретные реализации: HTTP handler, DB repo, Kafka consumer) — зависимости направлены **внутрь**, к домену.
- Цель: домен тестируем и не завязан на фреймворки/инфраструктуру.
- По сути — это то же самое, что связка Repository+Service из примера выше, только возведённое в общий архитектурный принцип: `UserService` (домен) знает только про порт `UserRepository` (интерфейс), а `PostgresUserRepo` — это adapter, который можно заменить на любой другой, не трогая домен.

```go
// port — интерфейс, объявленный на стороне домена
type UserRepository interface {
    Save(ctx context.Context, u User) error
}

// domain — не знает, HTTP это, Postgres или Kafka снаружи
type UserService struct{ repo UserRepository }

// adapters — конкретные реализации portа, можно подключать/менять снаружи
type PostgresUserRepo struct{ db *sql.DB }
type InMemoryUserRepo struct{ data map[string]User } // например, для тестов
```

**DDD (Domain-Driven Design)**

Суть: проектировать код не "от базы данных" и не "от фреймворка", а **от бизнеса** — сначала глубоко понять предметную область и её правила, и уже это превратить в модель кода. Сложность реальных систем чаще всего живёт в самой предметной области (запутанные бизнес-правила), а не в технологиях — DDD даёт словарь понятий, чтобы с этой сложностью работать осознанно.

Разберём все термины на одном сквозном примере — интернет-магазин с доставкой.

- **Ubiquitous language (единый язык)** — термины из разговора с бизнесом/аналитиками должны дословно попадать в код. Если бизнес говорит "клиент оформил Заказ" — в коде должен быть тип `Order`, а не `Transaction` или `GenericEntity`. Это убирает постоянный "перевод" бизнес-терминов в технические и обратно, на котором обычно теряется смысл и рождаются баги.

- **Bounded context (ограниченный контекст)** — в большой системе одно и то же слово в разных частях бизнеса означает **разное**. "Продукт" для отдела продаж — это название, фото, цена. "Продукт" для склада — это количество единиц, полка, партия. Это не одна модель с кучей полей "на все случаи" — это **две разные модели**, которые просто называются одинаково. Bounded context — явная граница, внутри которой слово имеет один смысл.

```go
// в контексте "Sales" — свой Product, в контексте "Warehouse" — свой,
// это осознанно два разных типа, а не одна "универсальная" структура на всё
package sales

type Product struct {
    ID    string
    Name  string
    Price Money
}

package warehouse

type Product struct {
    SKU      string
    Quantity int
    Shelf    string
}
```

- **Entity vs Value Object** — Entity важно **кто именно** это (есть identity/id): два пользователя с одинаковым именем "Иван Иванов" — разные Entity, потому что у них разный id. Value Object важно только **что** это, а не какой конкретно экземпляр: `Money{100, "USD"}` сравнивается по содержимому — если у двух `Money` совпали Amount и Currency, для системы это одно и то же значение.

```go
// Entity — сравнение по ID, а не по содержимому полей
type Customer struct {
    ID   string // identity — по нему определяем, "тот же" это клиент или нет
    Name string
}

// Value Object — сравнение по значению, immutable (не имеет смысла "менять" Money, только заменить целиком)
type Money struct {
    Amount   int64
    Currency string
}

m1 := Money{Amount: 100, Currency: "USD"}
m2 := Money{Amount: 100, Currency: "USD"}
fmt.Println(m1 == m2) // true — оба объекта "одинаковы" по значению, хотя это разные переменные
```

- **Aggregate / Aggregate root** — группа объектов, которые должны меняться согласованно, соблюдая бизнес-правила (инварианты). Если разрешить любому коду напрямую менять список позиций внутри заказа, легко случайно нарушить правило вроде "в заказе не может быть 0 позиций" или "сумма не может уйти в минус". Aggregate root (здесь — `Order`) — единственная "дверь" в группу: весь внешний код обязан менять состав заказа только через его методы, не трогая `OrderItem` напрямую в обход проверок.

```go
type Order struct {
    ID    string
    items []OrderItem // не экспортировано — снаружи пакета нельзя изменить напрямую, только через методы ниже
}

func (o *Order) AddItem(item OrderItem) error {
    if item.Qty <= 0 {
        return errors.New("qty must be positive") // бизнес-правило (инвариант) охраняет сам aggregate root
    }
    o.items = append(o.items, item)
    return nil
}

func (o *Order) RemoveItem(sku string) error {
    if len(o.items) == 1 {
        return errors.New("order must have at least one item") // ещё один инвариант заказа
    }
    // ... удаление
    return nil
}
```

**Паттерны распределённых систем**
- **Saga** — распределённая транзакция как последовательность локальных транзакций с компенсирующими действиями при откате. Choreography (через события) vs Orchestration (через координатора).
- **Outbox** — решает проблему dual-write (записать в БД + отправить в очередь атомарно): пишем событие в outbox-таблицу в той же транзакции, отдельный relay-процесс публикует его в брокер.
- **CQRS** — разделение модели записи (command) и модели чтения (query), часто разные хранилища/схемы.
- **Circuit Breaker** — защита от каскадных отказов при вызове нестабильного сервиса. Состояния: Closed (норма) → Open (после N ошибок, запросы сразу фейлятся) → Half-Open (пробные запросы) → Closed/Open.

```go
// Saga (orchestration, псевдокод): заказ → оплата → резерв склада;
// если резерв склада упал — вызываем компенсацию для уже прошедших шагов
func PlaceOrderSaga(order Order) error {
    if err := paymentService.Charge(order); err != nil {
        return err
    }
    if err := warehouseService.Reserve(order); err != nil {
        paymentService.Refund(order) // компенсация уже выполненного шага
        return err
    }
    return nil
}

// Outbox: событие пишем в той же транзакции БД, что и сам заказ —
// либо оба изменения применятся, либо ни одно (atomicity), а не "заказ сохранён, но событие потерялось"
tx, _ := db.Begin()
tx.Exec("INSERT INTO orders(...) VALUES (...)")
tx.Exec("INSERT INTO outbox(event_type, payload) VALUES ('order.created', $1)", payload)
tx.Commit()
// отдельный relay-процесс читает outbox и публикует в Kafka/RabbitMQ

// CQRS: запись и чтение идут через разные модели/пути
func CreateOrder(cmd CreateOrderCommand) error { /* пишет в основную БД (write model) */ return nil }
func GetOrderSummary(id string) (OrderSummaryView, error) { /* читает из денормализованной read-модели */ return OrderSummaryView{}, nil }

// Circuit Breaker: после N ошибок подряд — сразу fail-fast, не дожидаясь таймаута каждого вызова
type CircuitBreaker struct {
    failures  int
    threshold int
    open      bool
}

func (cb *CircuitBreaker) Call(fn func() error) error {
    if cb.open {
        return errors.New("circuit open: fast fail")
    }
    if err := fn(); err != nil {
        cb.failures++
        if cb.failures >= cb.threshold {
            cb.open = true // переход Closed → Open
        }
        return err
    }
    cb.failures = 0
    return nil
}
```

**Эволюция систем**
- Strangler Fig — постепенная замена legacy-системы новой через прокси/маршрутизацию, а не big-bang переписывание.
- Миграции без даунтайма — expand-contract (сначала добавить новое, поддержать оба варианта, потом убрать старое), dual write/read.
- Техдолг — осознанный trade-off скорости сейчас против стоимости изменений потом; важно уметь объяснить, когда он оправдан.

```
// Strangler Fig: прокси постепенно переключает трафик со старого сервиса на новый
// /api/orders/*  → сначала 100% на legacy-monolith
//                → потом по частям (10%, 50%...) на new-order-service
//                → в конце legacy-monolith можно выключить

// Expand-contract при миграции схемы БД (пример: переименование колонки email → contact_email)
// 1. expand:    ALTER TABLE users ADD COLUMN contact_email TEXT;      -- добавили новое, старое живо
//               (приложение пишет в оба поля одновременно — dual write)
// 2. migrate:   UPDATE users SET contact_email = email;               -- бэкафилл существующих данных
// 3. contract:  ALTER TABLE users DROP COLUMN email;                  -- убрали старое, когда все перешли
```

**Технический долг подробнее**

Аналогия с финансовым долгом и объясняет суть: можно "занять" скорость сейчас (упростить решение, срезать угол, не написать тесты) ценой того, что потом изменения в этом месте будут стоить дороже — как проценты по кредиту. Как и с деньгами, долг — это не всегда плохо: иногда осознанно взять его — правильное решение (успеть к дедлайну, быстро проверить гипотезу на рынке), проблема начинается, когда долг накапливается **неосознанно** и никто не планирует его отдавать.

Удобный фреймворк для собеседования — **квадрант техдолга** (Martin Fowler): по двум осям — **осознанный/неосознанный** и **разумный/безрассудный**.

| | Осознанный | Неосознанный |
|---|---|---|
| **Разумный (prudent)** | "Знаем, что делаем по-простому, чтобы успеть к релизу, заведём тикет на доработку" | "Только сейчас, сделав фичу, поняли, как надо было спроектировать с самого начала" — нормальная часть обучения на проекте |
| **Безрассудный (reckless)** | "Нет времени на тесты" (и осознанно решили всё равно не писать) | Просто не знали, как делать правильно, и даже не задумались об этом |

- Практический вывод: технический долг сам по себе — это инструмент, но он должен быть **видимым** (заведён тикет/TODO с контекстом) и **обсуждён** с командой/продактом как компромисс, а не тихо закопан в коде — иначе он превращается в "неосознанный", и его цену никто не может оценить, пока не станет слишком поздно (фича начинает буксовать, баги множатся именно в этом месте).

```go
// пример осознанного, отслеживаемого техдолга —
// не "просто заглушка", а явный маркер trade-off с контекстом и планом на будущее
func (s *OrderService) NotifyCustomer(ctx context.Context, o Order) error {
    // TODO(TECH-482): синхронный вызов email-провайдера в критическом пути заказа —
    // осознанно оставили так к релизу 15.11, чтобы успеть в срок.
    // Правильное решение — вынести в очередь (Kafka) и обрабатывать асинхронно,
    // иначе падение email-провайдера будет ронять оформление заказа целиком.
    // Тикет на рефакторинг заведён, приоритет — следующий спринт после релиза.
    return s.emailClient.Send(ctx, o.CustomerEmail, "order confirmed")
}
```

- Чем это отличается от просто "плохого кода": плохой код — это неосознанное/безрассудное решение без всякого trade-off в пользу скорости. Техдолг в здоровом виде — это именно **сознательный выбор** с понятной ценой и следом в трекере, который команда планирует "отдать".

---

### 3. Производительность

**pprof**
- Виды профилей: CPU (`cpu.prof`), heap (аллокации/утечки памяти), goroutine (сколько горутин и где висят), block/mutex (contention).
- Подключение: `import _ "net/http/pprof"` + `go tool pprof http://.../debug/pprof/profile`.
- Флеймграфы для визуализации горячих точек.

**Что за виды профилей и что они показывают**
- **CPU profile** — где программа реально тратит процессорное время (какие функции "горячие"). Собирается с семплированием — рантайм периодически (по умолчанию ~100 раз/сек) фиксирует, в какой функции сейчас исполнение, и строит статистику.
- **Heap profile** — сколько и где было зааллоцировано памяти (по месту в коде, где вызван `make`/`new`/литерал структуры и т.п.). Используется и для поиска "почему память не освобождается" (утечки), и для поиска "где слишком много лишних аллокаций" (нагрузка на GC).
- **Goroutine profile** — снимок всех живых горутин и стека вызовов каждой — незаменим для поиска "горутина утекла и висит вечно" (goroutine leak), например, забытый `<-ch` без таймаута/отмены.
- **Block/mutex profile** — где горутины простаивают в ожидании (заблокированы на канале, `sync.Mutex`, syscall) — помогает найти contention (борьбу за один и тот же лок), которая тормозит параллельность.

**Два способа подключить pprof**

1) Живой сервис — HTTP-эндпоинт (самый частый способ в проде):
```go
import (
    "net/http"
    _ "net/http/pprof" // побочный эффект импорта — регистрирует хендлеры на /debug/pprof/*
)

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil)) // отдельный порт, не публичный!
    }()
    // ... основной код сервиса
}
```

2) Бенчмарк/тест — снятие профиля из `go test` без правки кода сервиса:
```bash
go test -bench=. -cpuprofile=cpu.prof -memprofile=mem.prof ./...
```

**Снятие и анализ профиля**
```bash
# снять CPU-профиль за 30 секунд с работающего сервиса и открыть интерактивный анализ
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# heap-профиль — текущее состояние памяти прямо сейчас
go tool pprof http://localhost:6060/debug/pprof/heap

# внутри интерактивной сессии pprof:
# top        — топ функций по времени/памяти
# list FuncName — построчная разбивка конкретной функции
# web        — открыть граф вызовов в браузере (нужен graphviz)

# флеймграф сразу в браузере, без ручных команд — самый наглядный способ
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=30
```

**Пример: находим лишние аллокации через benchmark + pprof**
```go
func ConcatNaive(parts []string) string {
    result := ""
    for _, p := range parts {
        result += p // каждая конкатенация строки — новая аллокация (string immutable)
    }
    return result
}

func BenchmarkConcatNaive(b *testing.B) {
    parts := make([]string, 1000)
    for i := range parts {
        parts[i] = "x"
    }
    b.ReportAllocs() // покажет allocs/op в выводе бенчмарка
    for i := 0; i < b.N; i++ {
        ConcatNaive(parts)
    }
}
```
```bash
go test -bench=ConcatNaive -benchmem
# BenchmarkConcatNaive-8   5000   250000 ns/op   500000 B/op   999 allocs/op
# 999 allocs/op — явный сигнал: на каждой итерации 999 лишних аллокаций
```
Дальше `go tool pprof -alloc_objects mem.prof` + `top`/`list ConcatNaive` точно покажет, что аллокации идут в строке `result += p` — и решение стандартное: `strings.Builder`, который переиспользует один growing buffer вместо аллокации новой строки на каждой итерации.

**GC в Go**
- Concurrent, non-generational, tri-color mark-and-sweep.
- Работает параллельно с программой, короткие STW-паузы (в основном на старте/конце фазы).
- `GOGC` — управляет частотой запуска GC (по умолчанию 100 = запуск при удвоении live heap); `GOMEMLIMIT` — soft-лимит памяти.
- Способы снизить нагрузку на GC: меньше аллокаций (переиспользование буферов, `sync.Pool`), избегать лишних указателей/интерфейсов там, где не нужно.

**Как работает tri-color mark-and-sweep (на пальцах)**
- Каждый объект в куче помечается одним из трёх "цветов": **белый** (потенциальный мусор — по умолчанию все объекты в начале цикла), **серый** (объект достижим, но его "соседи" — на что он ссылается — ещё не проверены), **чёрный** (объект достижим и все его ссылки уже проверены).
- Алгоритм: стартуем от корней (глобальные переменные, стеки горутин) — они сразу серые. Дальше берём серый объект → красим в чёрный → все объекты, на которые он ссылается, красим в серый (если были белыми). Повторяем, пока серых не останется.
- Когда серых объектов больше нет — всё, что осталось **белым**, недостижимо из корней → это мусор, и sweep-фаза физически освобождает эту память.
- "Concurrent" означает, что mark-фаза идёт **параллельно** с работающей программой (программа продолжает аллоцировать и мутировать указатели), а не останавливает мир на всё время сборки — короткие Stop-The-World паузы нужны только в начале (включить write barrier, зафиксировать корни) и в конце (досчитать) цикла.
- **Write barrier** — механизм, который "подстраховывает" конкурентную сборку: если программа во время mark-фазы записывает новую ссылку в объект, write barrier следит, чтобы этот объект не был ошибочно помечен мусором (не "потерялся" между цветами, пока GC ещё работает).
- **Non-generational**: в отличие от многих других рантаймов (JVM), Go GC не делит объекты на "молодое/старое поколение" — сканирует всю живую кучу каждый цикл. Компенсируется это тем, что Go активно использует **escape analysis**, чтобы вообще не класть в кучу то, что может безопасно жить на стеке горутины (а стек очищается тривиально, без участия GC — просто схлопывается при возврате из функции).

**Escape analysis — что уходит в кучу, а что остаётся на стеке**
```go
// НЕ уходит в кучу (stays on stack): компилятор видит,
// что x не "убегает" за пределы функции — просто дешёвая работа со стеком
func sum(a, b int) int {
    x := a + b
    return x
}

// уходит в кучу (escapes to heap): возвращается указатель на локальную
// переменную — она обязана пережить возврат из функции, стек для этого не годится
func newCounter() *int {
    x := 0
    return &x // x "escapes" — компилятор аллоцирует его в куче
}
```
```bash
# посмотреть решения escape analysis для конкретного файла
go build -gcflags="-m" ./...
# вывод покажет строки вида:
# ./main.go:10:9: &x escapes to heap
# ./main.go:4:6: x does not escape
```

**GOGC и GOMEMLIMIT**
- `GOGC=100` (по умолчанию) — GC запускается, когда live heap (объём живых, не мусорных данных после предыдущего цикла) удваивается. `GOGC=200` — реже запускать GC (больше памяти "про запас", меньше нагрузка на CPU от сборок); `GOGC=50` — чаще (меньше памяти, больше CPU на GC). `GOGC=off` — отключить полностью (обычно только для коротких CLI-утилит/тестов).
- `GOMEMLIMIT` (с Go 1.19) — soft-лимит на общую память процесса, независимо от `GOGC`: GC будет собирать агрессивнее, чтобы не превысить лимит — полезно в контейнерах с жёстким memory limit (K8s), чтобы не словить OOMKilled раньше, чем среагирует GOGC-эвристика.

```bash
# посмотреть работу GC вживую — размер кучи, паузы, % CPU на GC
GODEBUG=gctrace=1 ./myapp
# gc 1 @0.004s 2%: 0.02+0.4+0.01 ms clock, ... -> 4->6->3 MB, 8 MB goal
```

**Снижение нагрузки на GC на практике**
```go
// плохо: на каждый вызов — новая аллокация буфера в куче,
// при высокой нагрузке это много лишней работы для GC
func Process(data []byte) []byte {
    buf := make([]byte, 0, 1024)
    buf = append(buf, data...)
    return buf
}

// хорошо: sync.Pool переиспользует уже выделенные буферы между вызовами,
// вместо аллокации+сборки нового буфера на каждый Process
var bufPool = sync.Pool{
    New: func() any { return make([]byte, 0, 1024) },
}

func Process(data []byte) []byte {
    buf := bufPool.Get().([]byte)
    defer bufPool.Put(buf[:0]) // возвращаем в пул, обнулив длину
    buf = append(buf, data...)
    result := make([]byte, len(buf))
    copy(result, buf) // копия наружу — buf ещё вернётся в пул и может быть переиспользован
    return result
}
```

**Конкурентность**
- Планировщик Go — модель **GMP**: Goroutine, Machine (OS-поток), Processor (логический процессор, `GOMAXPROCS`).
- Горутины дешёвые (стартовый стек ~2KB, растёт динамически), но не бесплатные — тысячи ок, миллионы — уже нагрузка на планировщик и память.

**GMP-модель подробнее**
- **G (Goroutine)** — единица работы: сама горутина, её стек (изначально ~2KB, растёт/уменьшается динамически по необходимости) и её состояние выполнения. В моменте могут существовать сотни тысяч G.
- **M (Machine)** — реальный OS-поток, тот, кого видит операционная система через `clone`/`pthread_create`. M — это то, что реально исполняет код на ядре CPU.
- **P (Processor)** — логический "разрешение на выполнение", а не CPU-ядро физически. Количество P = `GOMAXPROCS` (по умолчанию = число ядер CPU). У каждого P есть собственная **локальная очередь горутин** (local run queue) — небольшая, до 256 штук.
- Правило: чтобы M мог исполнять Go-код, ему обязательно нужен привязанный P (`M + P` = "воркер"). Горутин может быть в тысячи раз больше, чем P — они просто ждут своей очереди на исполнение через конкретный P.

**Как это работает вместе**
1. Новая горутина (`go f()`) кладётся в локальную очередь текущего P (или в глобальную очередь, если локальная переполнена).
2. M, привязанный к этому P, берёт горутины из его локальной очереди по одной и исполняет.
3. **Work stealing**: если у какого-то P опустела очередь, а у соседнего P — работы много, свободный M "ворует" часть горутин из чужой очереди — это то, что балансирует нагрузку между ядрами без ручного вмешательства.
4. **Блокирующий syscall** (например, чтение файла) — M, застрявший в syscall, "отдаёт" свой P другому свободному M, чтобы P не простаивал, пока один поток ждёт ядро ОС. Как только syscall завершается, старый M пытается вернуть себе P (или встаёт в очередь ожидания свободного P).
5. **Сетевой I/O — особый случай**: вместо блокировки целого OS-потока на сетевом вызове, горутина "паркуется" (parked) через встроенный **netpoller** (epoll/kqueue/IOCP под капотом), а M с P продолжают исполнять другие горутины. Когда данные приходят — горутина возвращается в очередь на исполнение. Именно поэтому в Go можно спокойно держать 10 000+ горутин, ждущих сетевых ответов, не тратя по одному OS-потоку на каждую (в отличие от классической модели "поток на соединение").

```go
// GOMAXPROCS определяет количество P — по умолчанию runtime.NumCPU()
fmt.Println(runtime.GOMAXPROCS(0)) // 0 = только прочитать текущее значение, не менять

// искусственно ограничить параллелизм одним P — весь код будет
// исполняться последовательно на одном OS-потоке (полезно для дебага гонок по логике,
// не для продакшена)
runtime.GOMAXPROCS(1)

// посмотреть, сколько горутин сейчас живо — удобно для диагностики goroutine leak
fmt.Println(runtime.NumGoroutine())
```

```go
// наглядно: горутины дёшево создавать, но не бесплатно —
// 100k горутин ок по памяти (100k * ~2KB стартовый стек ≈ 200MB по потолку,
// на практике меньше — большинство используют стек по минимуму),
// но каждая всё равно требует внимания планировщика
func main() {
    var wg sync.WaitGroup
    for i := 0; i < 100_000; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            _ = id // условная лёгкая работа
        }(i)
    }
    wg.Wait()
}
// для сравнения: создать 100 000 настоящих OS-потоков (M без модели G)
// на большинстве систем либо не получится, либо положит машину —
// поток ОС весит мегабайты стека и дорог для ядра в создании/переключении контекста
```

**Backpressure**
- Механизм торможения источника, когда потребитель не успевает.
- В Go: buffered channel как ограничитель (producer блокируется, когда канал полон), worker pool с bounded queue, rate limiting (`golang.org/x/time/rate`).
- Проблема, которую это решает: если producer быстрее consumer и ничего не тормозит producer — очередь/буфер растёт неограниченно → память кончается → падение. Backpressure явно "передаёт давление" на источник, чтобы он либо подождал, либо начал сам сбрасывать лишнее (graceful degradation), вместо неконтролируемого падения под нагрузкой.

```go
// buffered channel как естественный ограничитель:
// когда канал заполнен (100 элементов), Send блокируется —
// это и есть backpressure — producer не может убежать вперёд потребителя
jobs := make(chan Job, 100)

go func() { // consumer — работает со своей скоростью
    for job := range jobs {
        process(job)
    }
}()

for _, j := range incomingJobs {
    jobs <- j // блокируется, если consumer не успевает и канал полон
}

// rate limiting через token bucket — ограничить скорость источника явно,
// а не полагаться только на размер буфера
limiter := rate.NewLimiter(rate.Limit(100), 10) // 100 запросов/сек, burst 10

func handle(ctx context.Context) error {
    if err := limiter.Wait(ctx); err != nil { // блокируется/отменяется по ctx, пока не будет "токена"
        return err
    }
    return doWork()
}
```

**Capacity planning / latency-cost**
- Оценка требуемого RPS, latency budget (сколько времени на каждый шаг цепочки вызовов).
- Нагрузочное тестирование (load/stress test) для проверки лимитов.
- Типичные оптимизации: кэширование, батчинг запросов, connection pooling, устранение N+1 запросов к БД.
- Суть capacity planning: заранее посчитать, сколько ресурсов (инстансов, CPU, соединений к БД) нужно, чтобы выдержать ожидаемую нагрузку с заданным SLA — а не узнавать это по факту падения в проде под нагрузкой.
- **Latency budget** — общий SLA (например, "ответ за 200ms") раскладывается по шагам цепочки вызовов, чтобы понимать, где узкое место и сколько "остаётся" на каждый шаг.

```
Пример latency budget для эндпоинта с SLA p99 = 200ms:

  API Gateway (auth, routing)         10ms
  → Service A (бизнес-логика)         20ms
  → запрос к Postgres                 50ms
  → запрос к внешнему API             90ms   ← самая дорогая часть бюджета
  → сериализация ответа                5ms
  --------------------------------------
  Итого                              175ms   (25ms запас до SLA)

Если внешний API начинает отвечать за 150ms вместо 90ms — бюджет уже не сходится,
и понятно, что оптимизировать нужно именно этот шаг (например, кэшировать его ответ),
а не гадать, "что вообще тормозит".
```

- **Оценка RPS**: например, 500 000 запросов в день, пик нагрузки — не равномерно, а условно 20% трафика приходится на "часы пик" → нужно считать не средний RPS, а **пиковый** (peak RPS), с запасом (обычно ×1.5–2 от замеренного пика) на непредвиденные всплески.
- **Нагрузочное тестирование** — инструменты вроде `k6`/`vegeta`/`hey` симулируют целевой RPS и показывают, на каком уровне нагрузки latency начинает деградировать или сервис начинает отдавать ошибки — так находят реальный потолок, а не расчётный на бумаге.

```go
// пример типичной оптимизации бюджета: N+1 запросов к БД — самый частый убийца latency budget
// плохо: 1 запрос за списком + N отдельных запросов за деталями каждого элемента
rows, _ := db.Query("SELECT id FROM orders WHERE user_id = $1", userID)
var orderIDs []string
for rows.Next() {
    var id string
    rows.Scan(&id)
    orderIDs = append(orderIDs, id)
}
for _, id := range orderIDs {
    itemRows, _ := db.Query("SELECT * FROM order_items WHERE order_id = $1", id) // N лишних round-trip'ов к БД
    _ = itemRows
}

// хорошо: один batched-запрос вместо N
items, _ := db.Query("SELECT * FROM order_items WHERE order_id = ANY($1)", orderIDs)
```

---

### 4. Сетевые протоколы. Основы

**Модели**
- OSI (7 уровней, теоретическая): физический, канальный, сетевой, транспортный, сеансовый, представления, прикладной.
- TCP/IP (практическая, 4 уровня): network access, internet (IP), transport (TCP/UDP), application (HTTP, DNS...).

| OSI (7 уровней) | TCP/IP (4 уровня) | Пример |
|---|---|---|
| 7. Прикладной | Application | HTTP, DNS, gRPC |
| 6. Представления | Application | TLS/шифрование, кодировки |
| 5. Сеансовый | Application | управление сессией (частично) |
| 4. Транспортный | Transport | TCP, UDP |
| 3. Сетевой | Internet | IP, маршрутизация |
| 2. Канальный | Network Access | Ethernet, MAC-адреса |
| 1. Физический | Network Access | кабель, радиоволны |

- На собесе достаточно объяснить идею: OSI — детальная учебная модель "для понимания", TCP/IP — то, чем реально устроен интернет; уровни 5-7 OSI на практике почти всегда сливаются в одно "приложение" в TCP/IP-модели.

**TCP vs UDP**
- TCP: соединение (handshake — 3-way: SYN, SYN-ACK, ACK), гарантия доставки и порядка, контроль перегрузки, дороже.
- UDP: без соединения, без гарантий, быстрее, используется там, где важна скорость больше надёжности (видео/аудио, DNS-запросы, QUIC поверх UDP).

```go
// TCP: соединение устанавливается заранее (handshake), потом идёт обмен данными
conn, err := net.Dial("tcp", "example.com:80")
if err != nil {
    log.Fatal(err)
}
defer conn.Close()
conn.Write([]byte("GET / HTTP/1.1\r\nHost: example.com\r\n\r\n"))

// UDP: нет установки соединения — просто отправка датаграммы,
// доставка и порядок ничем не гарантированы
conn, err := net.Dial("udp", "8.8.8.8:53")
if err != nil {
    log.Fatal(err)
}
defer conn.Close()
conn.Write(dnsQueryBytes) // "отправили и забыли" — нет подтверждения на уровне UDP
```

**IP и порты**
- IP-адрес идентифицирует хост, порт — конкретный процесс/сервис на хосте.
- Публичные vs приватные адреса, NAT.
- **NAT (Network Address Translation)** — механизм, который подменяет приватный IP-адрес устройства (например, `192.168.1.5`) на один публичный IP роутера при выходе в интернет (и обратно при получении ответа), позволяя множеству устройств в локальной сети делить один публичный IP.

```go
// сервер слушает конкретный порт на конкретном (или всех) сетевом интерфейсе
listener, err := net.Listen("tcp", ":8080") // "" перед двоеточием = слушать на всех интерфейсах
if err != nil {
    log.Fatal(err)
}
defer listener.Close()

for {
    conn, err := listener.Accept() // блокируется, пока не подключится клиент
    if err != nil {
        continue
    }
    go handleConn(conn) // одна горутина на соединение — типичный паттерн Go TCP-сервера
}
```
- Приватные диапазоны (не маршрутизируются напрямую в интернете, требуют NAT для выхода наружу): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — это то, что обычно видно внутри Docker-сети/K8s-кластера/домашнего роутера.

**Как считается диапазон по маске подсети (CIDR)**
- IPv4-адрес — 32 бита. Запись `IP/N` означает: первые `N` бит — фиксированная "сетевая часть" (одинакова для всех адресов диапазона), оставшиеся `32-N` бит — "хостовая часть", свободная → размер диапазона = 2^(32-N) адресов.
- Маска подсети — то же самое `N`, записанное как IP-подобная строка: `N` единиц подряд, затем нули, по 8 бит в октете.

```
10.0.0.0/8      маска 255.0.0.0      → зафиксирован 1 октет,  свободно 24 бита → 10.0.0.0 — 10.255.255.255
172.16.0.0/12   маска 255.240.0.0    → зафиксировано 12 бит,  свободно 20 бит  → 172.16.0.0 — 172.31.255.255
192.168.0.0/16  маска 255.255.0.0    → зафиксировано 2 октета, свободно 16 бит → 192.168.0.0 — 192.168.255.255
```
- Правило: чем **больше** число после `/`, тем **меньше** бит остаётся под хосты, тем **меньше** адресов в подсети (`/24` — 256 адресов, классическая "домашняя" подсеть; `/32` — ровно один конкретный адрес). Это то же самое CIDR, что используется в `kubectl get pods -o wide` при разборе Pod CIDR или в правилах Security Group/firewall (`0.0.0.0/0` — "весь интернет").

```go
// разбор CIDR программно — то же самое, что live-математика выше, но через net-пакет
_, network, err := net.ParseCIDR("172.16.0.0/12")
fmt.Println(network)                        // 172.16.0.0/12
fmt.Println(network.Contains(net.ParseIP("172.20.5.1"))) // true — попадает в диапазон
fmt.Println(network.Contains(net.ParseIP("172.32.0.1"))) // false — уже за пределами /12
```

**DNS**
- Разрешение доменного имени в IP.
- Основные записи: A (IPv4), AAAA (IPv6), CNAME (алиас), MX (почта), TXT.
- Иерархия: root → TLD → authoritative NS; кэширование на всех уровнях, управляется TTL записи.

```go
// разрешение имени в IP-адреса программно
ips, err := net.LookupHost("example.com")
fmt.Println(ips) // ["93.184.216.34"]

// более детальный lookup конкретного типа записи, например MX
mxRecords, err := net.LookupMX("example.com")
```
```bash
# посмотреть DNS-запись и увидеть TTL/цепочку резолва вручную
dig example.com A
dig example.com CNAME
```
- Практическое следствие TTL: если поменяли IP за DNS-именем (например, при переезде на новый сервер), клиенты с закэшированной записью будут ходить по старому адресу, пока не истечёт TTL — отсюда практика заранее снижать TTL перед плановой миграцией.

**VPN**
- Создаёт зашифрованный туннель поверх публичной сети, эмулируя приватную сеть.
- Протоколы: IPsec, WireGuard, OpenVPN (для общего понимания, не для глубокого экзамена).

```
# идея туннелирования: обычный пакет оборачивается в зашифрованный "конверт"
# и передаётся через публичную сеть, а на другом конце распаковывается —
# для промежуточных узлов в интернете виден только зашифрованный трафик до VPN-сервера,
# а не то, что внутри (реальный IP/порт назначения, содержимое)

Клиент → [зашифрованный туннель через интернет] → VPN-сервер → внутренняя сеть/интернет от имени VPN-сервера
```
- На практике для бэкенд-разработчика чаще всего это всплывает как "доступ к внутренним ресурсам компании (БД, admin-панели, K8s-кластеру) только через VPN" — то есть VPN здесь про периметр безопасности, а не про протокол, который придётся реализовывать самому.

---

### 5. HTTP / REST

**Методы и идемпотентность**

Два разных свойства, которые часто путают:
- **Safe (безопасный)** — метод вообще не должен менять состояние сервера (можно смело кэшировать, префетчить, дёргать ботами — ничего не сломается).
- **Идемпотентный** — повторный вызов с теми же параметрами даёт **тот же результат на сервере**, что и один вызов (само состояние после N одинаковых запросов не отличается от состояния после 1). Идемпотентность не требует отсутствия побочных эффектов — она требует, чтобы повторный вызов не производил *дополнительных* изменений.

| Метод | Идемпотентен | Safe | Смысл |
|---|---|---|---|
| GET | да | да | получить ресурс |
| HEAD | да | да | как GET, без тела ответа |
| **QUERY** | да | да | сложный поиск/фильтрация с телом запроса (новый метод, см. ниже) |
| PUT | да | нет | полная замена ресурса |
| DELETE | да | нет | удалить |
| POST | нет | нет | создать / произвольное действие |
| PATCH | нет* | нет | частичное изменение (*может быть идемпотентным в зависимости от реализации) |

```
# PUT идемпотентен: сколько раз ни повтори — результат тот же
# (ресурс с id=5 в итоге выглядит одинаково)
PUT /users/5 {"name": "Alice"}  # 1-й раз: обновили имя на Alice
PUT /users/5 {"name": "Alice"}  # 2-й раз: снова Alice — ничего не изменилось относительно 1-го раза

# POST НЕ идемпотентен: повтор создаёт новый ресурс каждый раз
POST /users {"name": "Alice"}  # создан user id=101
POST /users {"name": "Alice"}  # создан ЕЩЁ ОДИН user id=102 — состояние сервера отличается
```

**Метод QUERY — новый HTTP-метод (смесь GET и POST)**
- Проблема, которую решает: у GET нет тела запроса, а сложные фильтры/поиск (десятки полей, вложенные условия) в query string громоздки и упираются в лимиты длины URL. Из-за этого команды часто "нелегально" используют POST для чтения данных (`POST /users/search`), но POST не safe и не идемпотентен, не кэшируется браузерами/прокси и семантически означает "действие", а не "чтение".
- **QUERY** — метод, который сейчас проходит стандартизацию в IETF (черновик "safe method with body"): семантически он **safe и идемпотентен, как GET**, но, в отличие от GET, поддерживает **тело запроса, как POST** — специально под сложные read-only запросы.
- На практике: если фреймворк/сервер уже это поддерживает — можно ожидать чего-то вроде `QUERY /orders` с JSON-телом фильтра в запросе, и сервер обязан гарантировать, что такой запрос не меняет состояние (это часть контракта метода, а не просто "как договорились").

```go
// идея использования (когда метод станет широко поддерживаться в net/http и клиентах):
req, _ := http.NewRequest("QUERY", "https://api.example.com/orders", strings.NewReader(`{
  "filter": {"status": "paid", "createdAfter": "2026-01-01"},
  "sort": ["-createdAt"],
  "limit": 50
}`))
req.Header.Set("Content-Type", "application/json")
resp, _ := http.DefaultClient.Do(req)
// семантически — это чтение (safe/idempotent), просто с богатым телом вместо query-параметров
```
- Пока стандарт не везде поддержан инфраструктурой (прокси, кэши, некоторые клиенты) — на практике часто всё ещё используют `POST /resource/search` как компромисс, явно документируя в OpenAPI, что это read-only операция. Знать о существовании QUERY и уметь объяснить, какую проблему он решает — то, что стоит показать на собеседовании, даже если в проекте пока используется POST-based workaround.

**Коды состояния**
- **2xx (успех)**: 200 OK (есть тело ответа), 201 Created (создан новый ресурс, обычно + заголовок `Location`), 202 Accepted (принято в асинхронную обработку, результата ещё нет), 204 No Content (успех, но отвечать нечем — например, после DELETE).
- **3xx (редиректы/кэш)**: 301 (постоянный редирект, клиенты запоминают), 302 (временный), 304 Not Modified (говорит клиенту "используй свою кэш-копию, тело не пересылаем").
- **4xx (ошибка клиента)** — важно чётко различать смежные коды:
  - 400 Bad Request — запрос синтаксически некорректен (сломанный JSON, не тот тип поля).
  - 401 Unauthorized — сервер не понимает, **кто** ты (нет/невалидный токен) — фактически "не аутентифицирован".
  - 403 Forbidden — сервер точно знает, кто ты, но тебе **нельзя** это делать — "аутентифицирован, но не авторизован".
  - 404 Not Found — ресурса с таким ID не существует.
  - 409 Conflict — запрос корректен, но конфликтует с текущим состоянием (например, повторная регистрация с уже занятым email).
  - 422 Unprocessable Entity — синтаксически валиден (в отличие от 400), но семантически невалиден (нарушает бизнес-правило валидации, например `age: -5`).
  - 429 Too Many Requests — превышен rate limit.
- **5xx (ошибка сервера)**: 500 — необработанное исключение на самом сервере; 502 Bad Gateway — сервер-прокси получил невалидный ответ от upstream-сервиса; 503 Service Unavailable — сервис временно не может обработать запрос (перегружен/на техобслуживании); 504 Gateway Timeout — upstream-сервис не ответил вовремя. Отличие 502/503/504 друг от друга — частый вопрос: все три "про соседа", но 502 — сосед ответил ерундой, 503 — сосед сам сказал "не могу сейчас", 504 — сосед вообще не ответил за отведённое время.

**Принципы REST**
- **Stateless** — сервер не хранит состояние клиента (сессию) между запросами; каждый запрос должен содержать всё необходимое для его обработки (например, токен авторизации), а не полагаться на то, что сервер "помнит" предыдущий запрос. Это то, что позволяет свободно балансировать запросы одного клиента между разными инстансами сервера.
- **Ресурсы, а не действия** — URI называет *что это* (существительное), а не *что с этим сделать* (глагол): `/users/123/orders`, а не `/getUserOrders?id=123`. Само действие (получить/создать/удалить) выражается HTTP-методом, а не URL.
- **Единообразный интерфейс** — одни и те же методы/коды состояния означают одно и то же во всём API, клиенту не нужно знать нюансы каждого конкретного эндпоинта, чтобы понять базовое поведение.
- **HATEOAS** (Hypermedia as the Engine of Application State) — идея, что ответ API должен содержать не только данные, но и ссылки на доступные дальше действия (как в HTML — кликнул на ссылку и попал куда нужно, не зная URL заранее). На практике почти никто это не делает — большинство "RESTful" API на деле останавливаются на уровне "ресурсы + правильные методы/коды", без настоящего HATEOAS.

**Versioning**
- Через URI (`/v1/users`) — самый частый и простой способ, версия видна сразу в адресе, легко роутить на разные версии кода.
- Через заголовок (`Accept: application/vnd.api.v1+json` или кастомный `X-API-Version: 1`) — URL остаётся "чистым" и стабильным, но версию сложнее заметить визуально (не видна в логах доступа/браузере без спецсредств).
- Через query-параметр (`?version=1`) — используется реже, обычно как временное/дополнительное решение.

**Пагинация**
- **Offset** (`GET /orders?limit=20&offset=40`) — просто реализовать (`LIMIT 20 OFFSET 40` в SQL), но на больших `offset` деградирует по производительности (БД всё равно должна пересчитать и пропустить все строки до offset) и результат "плывёт", если между запросами страниц кто-то добавил/удалил записи (можно пропустить или продублировать элемент).
- **Keyset/cursor** (`GET /orders?after=id123&limit=20`) — вместо смещения передаём "указатель" на последний увиденный элемент (`WHERE id > 'id123' ORDER BY id LIMIT 20`), сервер отдаёт следующие 20 записей от этой точки. Быстро на любом объёме данных (не зависит от глубины страницы) и не "плывёт" при параллельных вставках, но не даёт свободно прыгнуть на произвольную страницу N (только "вперёд"/"назад" от текущей позиции).

**Единый формат ошибок**
- Все эндпоинты API должны возвращать ошибки в одной структуре — клиенту не нужно каждый раз гадать формат, плюс легко централизованно логировать/мониторить по `code`.
```json
{
  "code": "ORDER_NOT_FOUND",
  "message": "Order with id 42 was not found",
  "details": [
    { "field": "order_id", "issue": "does not exist" }
  ]
}
```
- Маппинг доменных ошибок (`ErrOrderNotFound`, `ErrInsufficientFunds`) в конкретный HTTP-код и такую структуру обычно делается в одном месте — middleware или общей error-handling функции в HTTP-слое, а не разбросан по каждому handler'у отдельно.

**OpenAPI и совместимость**
- Контракт-first подход: спецификация (YAML/JSON) — источник истины, codegen генерирует из неё DTO/клиентов/серверные заглушки, вместо ручного поддержания синхронности кода и документации.
```yaml
paths:
  /users/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string }
      responses:
        '200':
          content:
            application/json:
              schema:
                type: object
                properties:
                  id: { type: string }
                  name: { type: string }
```
- Backward-compatible изменения: добавление **опционального** поля в ответ/запрос — безопасно (старые клиенты его просто не заметят). Удаление поля, переименование, смена типа, превращение опционального поля в обязательное, ужесточение валидации — всё это **breaking change**, требующий новой major-версии контракта, а не тихой правки существующей.

**Надёжность**
- **Timeouts** — обязательны на каждый внешний вызов, и на клиенте, и на сервере: без таймаута один зависший upstream-сервис может выесть все свободные горутины/соединения вызывающего сервиса и уронить его целиком.
- **Retries с exponential backoff + jitter** — при ошибке ждём перед повтором не фиксированное время, а растущее (1s, 2s, 4s...), плюс случайный "джиттер", чтобы множество клиентов не забарабанили upstream синхронно в одну и ту же миллисекунду после сбоя ("thundering herd"). Ретраить безопасно только идемпотентные операции (или снабжать неидемпотентные idempotency key, чтобы сервер сам дедуплицировал повторы).
```go
func doWithRetry(ctx context.Context, fn func() error) error {
    var err error
    for attempt := 0; attempt < 5; attempt++ {
        if err = fn(); err == nil {
            return nil
        }
        backoff := time.Duration(1<<attempt) * time.Second           // 1s, 2s, 4s, 8s, 16s
        jitter := time.Duration(rand.Int63n(int64(backoff) / 2))     // до 50% случайного разброса
        select {
        case <-time.After(backoff + jitter):
        case <-ctx.Done():
            return ctx.Err()
        }
    }
    return err
}
```
- **Circuit breaker** — см. паттерны выше в разделе "Парадигмы и архитектура": защищает от того, чтобы retries по уже "мёртвому" upstream-сервису не усугубляли его перегрузку.

---

### 6. SOAP

- Протокол на основе XML, конверт (Envelope: Header + Body), строгий контракт через **WSDL**.
- Сильная типизация, встроенные стандарты (WS-Security, WS-ReliableMessaging).
- Тяжелее и многословнее REST, но даёт формальный контракт "из коробки" — используется в legacy enterprise/banking/gov интеграциях.
- На собеседовании достаточно: понимать, что это, чем отличается от REST (XML vs любой формат, RPC-подобный vs resource-based, WSDL vs OpenAPI), и что сейчас это скорее legacy.

**Как выглядит запрос**

Всё "заворачивается" в единый XML-конверт (Envelope), поверх обычно всё равно HTTP как транспорт:

```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <!-- метаданные: аутентификация, ID транзакции и т.п. -->
  </soap:Header>
  <soap:Body>
    <GetUserRequest xmlns="http://example.com/users">
      <UserId>123</UserId>
    </GetUserRequest>
  </soap:Body>
</soap:Envelope>
```

- **WSDL** (Web Services Description Language) — XML-документ, формально описывающий все доступные операции, их входные/выходные типы и адрес сервиса — это SOAP-аналог OpenAPI, но строже: клиентский код можно сгенерировать из WSDL почти всегда автоматически, и сервер обязан ему соответствовать байт в байт (нет "мягких" опциональных полей, как это принято в JSON-мире).
- Всегда работает по принципу **RPC** ("вызови операцию с такими аргументами", например `GetUser`), а не REST-принципу "ресурсов" (`GET /users/123`) — отсюда обычно всегда один и тот же URL-эндпоинт, а конкретная операция указывается внутри XML-тела, а не в URL/методе.

**SOAP vs REST — коротко**
| | SOAP | REST |
|---|---|---|
| Формат | только XML | любой (обычно JSON) |
| Стиль | RPC (вызов операций) | ресурсы + HTTP-методы |
| Контракт | WSDL (строгий, обязателен) | OpenAPI (обычно необязателен) |
| Транспорт | обычно HTTP, но не обязательно | HTTP |
| Встроенные стандарты | WS-Security, WS-ReliableMessaging (транзакционность, шифрование "из коробки") | ничего встроенного — всё поверх HTTP вручную (JWT, retries и т.д.) |
| Где встречается сейчас | legacy enterprise/banking/gov-интеграции | подавляющее большинство новых API |

Если в двух словах для собеседования: SOAP выигрывает там, где нужен жёсткий формальный контракт и встроенные корпоративные стандарты (банки, госсектор), но за счёт многословности и меньшей гибкости — поэтому новые проекты почти всегда выбирают REST (или gRPC для внутренних сервисов).

---

### 7. Security

**Аутентификация: Basic**
- `Authorization: Basic base64(user:password)` — не шифрование, просто кодирование → обязателен HTTPS.

```go
// base64 — это encoding, не encryption (см. разбор ниже в разделе "Шифрование") —
// декодируется в одну строку без всякого ключа, поэтому без HTTPS это равносильно
// передаче логина/пароля открытым текстом
creds := base64.StdEncoding.EncodeToString([]byte("alice:secret123"))
req.Header.Set("Authorization", "Basic "+creds)

// на сервере: декодировать и сравнить (в реальности — сравнивать bcrypt-хэш, не сам пароль)
decoded, _ := base64.StdEncoding.DecodeString(creds)
user, pass, _ := strings.Cut(string(decoded), ":")
```

**JWT (JSON Web Token)**
- Структура: `header.payload.signature` (все три части — base64url).
- Stateless — сервер не хранит сессию, всё нужное — в токене.
- Подпись: HMAC (симметрично, секрет общий) или RSA/ECDSA (асимметрично, приватный ключ у issuer, публичный — у проверяющих).
- Риски: нельзя штатно "отозвать" токен до истечения exp (нужен blacklist/короткий TTL + refresh token), не класть чувствительные данные в payload (он не зашифрован, только подписан).
- Хранение на клиенте: httpOnly cookie (защита от XSS) обычно безопаснее localStorage.

```go
// важно понимать: payload JWT читаем любым — это просто base64(json), без ключа.
// "подписан" ≠ "зашифрован" — подпись гарантирует, что токен не подделали,
// но не скрывает содержимое от того, кто его перехватит
token := "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMiLCJleHAiOjE3MDB9.SIGNATURE"
payloadJSON, _ := base64.RawURLEncoding.DecodeString(strings.Split(token, ".")[1])
fmt.Println(string(payloadJSON)) // {"sub":"123","exp":1700} — видно всем без всякого секрета

// создание и проверка (github.com/golang-jwt/jwt/v5)
claims := jwt.MapClaims{"sub": "123", "exp": time.Now().Add(time.Hour).Unix()}
tok := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
signed, _ := tok.SignedString([]byte("server-secret")) // тот самый HMAC-секрет

parsed, err := jwt.Parse(signed, func(t *jwt.Token) (any, error) {
    return []byte("server-secret"), nil // тот же секрет для проверки подписи
})
```

**OAuth2**
- Роли: Resource Owner (пользователь), Client (приложение), Authorization Server, Resource Server.
- Grant types: Authorization Code (+ PKCE для публичных клиентов) — основной flow для веб/мобайл; Client Credentials — сервис-к-сервису; (Implicit и Password grant — устаревшие, избегать).
- Access token (короткоживущий) vs Refresh token (долгоживущий, для получения новых access token).
- OAuth2 — про авторизацию (доступ к ресурсам), OpenID Connect (поверх OAuth2) — про аутентификацию (кто пользователь).

```
Authorization Code flow (упрощённо, самый частый в вебе):

1. Client редиректит пользователя на Authorization Server:
   GET /authorize?client_id=...&redirect_uri=...&response_type=code

2. Пользователь логинится и подтверждает доступ на стороне Authorization Server
   (Client вообще не видит логин/пароль пользователя — в этом весь смысл OAuth2)

3. Authorization Server редиректит обратно с одноразовым code:
   GET /callback?code=abc123

4. Client меняет code на токены — уже server-to-server запросом, без браузера:
   POST /token {code: "abc123", client_secret: "..."}
   → {access_token: "...", refresh_token: "...", expires_in: 3600}

5. Client дальше ходит в Resource Server с access_token в заголовке Authorization
```
- Client Credentials flow (сервис-к-сервису, без пользователя вообще) — сильно проще: сразу `POST /token {client_id, client_secret, grant_type: "client_credentials"}` → `access_token`.

**Сертификаты / TLS**
- TLS handshake (упрощённо): обмен сертификатами → проверка через цепочку доверия (CA) → согласование симметричного ключа сессии (асимметричная криптография только на этапе установления — подробнее про то, почему именно так, в разделе "Шифрование" ниже).
- PKI: Certificate Authority подписывает сертификат, привязывающий публичный ключ к домену/владельцу.
- Self-signed сертификаты — ок для dev/internal, не годятся для публичного продакшена (нет доверенной цепочки).

```go
// сервер с TLS "из коробки" в net/http — сертификат/ключ, подписанные доверенным CA
// (для публичного прода) или self-signed (для dev/internal)
log.Fatal(http.ListenAndServeTLS(":443", "cert.pem", "key.pem", handler))

// self-signed сертификат для локальной разработки — не имеет цепочки доверия до CA,
// поэтому браузер/клиент будет ругаться "сертификату не доверяют", если явно не разрешить
// openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

**CORS**
- Same-Origin Policy браузера — по умолчанию запрещает JS с одного origin делать запросы к другому.
- Preflight (`OPTIONS`-запрос) для "непростых" запросов, сервер отвечает заголовками `Access-Control-Allow-Origin/Methods/Headers`.
- CORS — это защита браузера, а не сервера (серверная авторизация всё равно обязательна).

```go
// сервер должен явно разрешить конкретные origin/методы — иначе браузер
// заблокирует ответ на JS-стороне ещё до того, как код увидит данные
func corsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Access-Control-Allow-Origin", "https://app.example.com") // не "*" если нужны cookie/credentials
        w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE")
        w.Header().Set("Access-Control-Allow-Headers", "Authorization, Content-Type")

        if r.Method == http.MethodOptions { // preflight — браузер спрашивает "а можно?" заранее
            w.WriteHeader(http.StatusNoContent)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```
- Важный нюанс: CORS не защищает от запросов не из браузера (curl, серверный код, Postman) — same-origin policy действует только на JS-код в браузере. Реальная защита ресурса — всегда серверная авторизация (токен/сессия), CORS лишь про то, каким сайтам браузер разрешит показать JS-коду ответ.

**Шифрование**
- Симметричное (AES) — один ключ, быстро, проблема безопасной передачи ключа.
- Асимметричное (RSA/ECC) — пара ключей (публичный/приватный), медленнее, используется для обмена ключами и подписей.
- Хэширование паролей — не sha256/md5 напрямую (быстрые = легко брутфорсить), а bcrypt/scrypt/argon2 (специально медленные + соль).
- HTTPS = HTTP + TLS.

**Три разные вещи, которые часто путают: encoding / hashing / encryption**
- **Encoding** (base64 и т.п.) — просто другое представление данных, **обратимо без всякого ключа** (см. пример с Basic auth выше) — это вообще не про безопасность.
- **Hashing** — **необратимое** преобразование в отпечаток фиксированной длины: из хэша нельзя восстановить исходные данные (в этом и цель — для паролей нам не нужно когда-либо получить пароль обратно, нужно только уметь его *проверить*).
- **Encryption** — **обратимое** преобразование данных с помощью ключа: тот, у кого есть ключ, может получить исходные данные обратно. Именно это нужно, когда данные должны быть прочитаны позже (сообщение, файл, трафик), в отличие от пароля.

**Симметричное шифрование (AES)**
- Один и тот же ключ и для шифрования, и для расшифровки. Быстро (в разы быстрее асимметричного), поэтому используется для шифрования всего объёма данных (bulk-трафик в TLS-сессии, шифрование файлов на диске).
- Проблема — как безопасно передать сам ключ второй стороне, если канал ещё не защищён (отсюда необходимость асимметричного шифрования на этапе обмена ключом, см. TLS handshake выше).
- Режим шифрования важен: **AES-GCM** (authenticated encryption) — современный стандарт, шифрует **и** проверяет целостность данных (нельзя незаметно подменить шифротекст). Старый режим **ECB** — не используется в проде, он не скрывает паттерны в данных (одинаковые блоки открытого текста дают одинаковые блоки шифротекста — классическая иллюстрация: зашифрованная ECB картинка, где всё равно виден силуэт оригинала).

```go
// AES-GCM: симметричное шифрование с проверкой целостности (authenticated encryption)
block, _ := aes.NewCipher(key) // key — 16/24/32 байта для AES-128/192/256
gcm, _ := cipher.NewGCM(block)

nonce := make([]byte, gcm.NonceSize()) // одноразовое значение — никогда не переиспользовать с одним ключом
rand.Read(nonce)

ciphertext := gcm.Seal(nonce, nonce, []byte("secret message"), nil) // шифротекст + встроенный nonce

// расшифровка — тем же ключом
nonce2, encrypted := ciphertext[:gcm.NonceSize()], ciphertext[gcm.NonceSize():]
plaintext, err := gcm.Open(nil, nonce2, encrypted, nil) // err != nil, если данные подменили — GCM это обнаружит
```

**Асимметричное шифрование (RSA/ECC)**
- Пара математически связанных ключей: то, что зашифровано публичным ключом, расшифровывается только приватным (и наоборот — используется для подписей).
- Медленнее симметричного на порядки, поэтому в реальных протоколах (TLS) не шифрует весь трафик — только "передаёт" общий симметричный ключ сессии в начале, дальше работает быстрый AES.
- ECC (Elliptic Curve Cryptography) — математически другой подход к той же задаче (пара ключей), даёт сравнимую с RSA стойкость при гораздо меньшей длине ключа → быстрее и легче, поэтому активно вытесняет RSA в современных протоколах (TLS 1.3, SSH, JWT — алгоритмы ES256 и т.п.).

```go
// цифровая подпись (не шифрование самого сообщения, а доказательство авторства + целостности):
// приватным ключом подписываем хэш сообщения, публичным — любой может проверить подпись
hash := sha256.Sum256([]byte("important message"))
signature, _ := rsa.SignPKCS1v15(rand.Reader, privateKey, crypto.SHA256, hash[:])

// проверка публичным ключом (доступен всем, в отличие от приватного)
err := rsa.VerifyPKCS1v15(publicKey, crypto.SHA256, hash[:], signature)
// err == nil означает: сообщение подписано владельцем privateKey и не было изменено после подписи
```

**Хэширование паролей**
```go
// bcrypt сам генерирует случайную соль и встраивает её в результат вместе с cost-фактором —
// поэтому одинаковые пароли двух разных пользователей дают РАЗНЫЕ хэши в базе
hashed, _ := bcrypt.GenerateFromPassword([]byte("user-password"), bcrypt.DefaultCost)
// например: $2a$10$N9qo8uLOickgx2ZMRZoMy.MqNL2SLIx7VkGyF...

err := bcrypt.CompareHashAndPassword(hashed, []byte("user-password")) // nil = пароль верный
```
- Почему не sha256/md5 напрямую: это hashing, но **быстрый** hashing — предназначен для целостности файлов, а не для секретов. Атакующий, укравший таблицу с sha256-хэшами, может перебирать миллиарды паролей в секунду на GPU. bcrypt/scrypt/argon2 — намеренно **медленные** (регулируемый cost-фактор), чтобы перебор занимал часы/годы вместо секунд даже на украденной базе.
- Соль (salt) — случайное значение, добавляемое к паролю перед хэшированием, уникальное для каждого пользователя. Без соли одинаковые пароли дают одинаковые хэши → атакующий может один раз построить "радужные таблицы" (rainbow tables) готовых хэшей популярных паролей и мгновенно сопоставлять их со всей украденной базой. С солью — это бессмысленно, каждый хэш приходится ломать отдельно.

**HTTPS = HTTP + TLS**
- TLS оборачивает обычный HTTP-трафик в защищённый канал: конфиденциальность (шифрование, никто по пути не прочитает), целостность (нельзя незаметно подменить данные), аутентификация сервера (сертификат подтверждает "это правда example.com", см. раздел про сертификаты выше).
- На уровне механики — именно та комбинация, что описана выше: асимметричная крипта только для handshake (обмен/согласование ключа сессии + проверка сертификата), дальше весь трафик — быстрый симметричный AES-GCM.

---

### 8. Распределённые системы

**CAP-теорема**
- Consistency, Availability, Partition tolerance — при сетевом разрыве (partition, который неизбежен) выбираем между C и A.
- CP-система (например, etcd/Zookeeper) — жертвует доступностью ради консистентности.
- AP-система (например, Cassandra) — жертвует консистентностью ради доступности (eventual consistency).

**CAP на конкретном сценарии**
- Представим кластер из двух узлов (A и B) с репликацией данных между ними, и между ними произошёл сетевой разрыв (partition) — они больше не видят друг друга, хотя оба живы и доступны клиентам со своей стороны.
- Partition Tolerance здесь не выбор — сеть **реально** может разорваться (кабель, свитч, datacenter), и распределённая система обязана как-то на это отреагировать, а не притворяться, что этого не бывает. Реальный выбор — только между C и A **на время разрыва**:
  - **CP-подход**: узел A получает запрос на запись, но не может подтвердить его на узле B (нет связи) → **отказывает** в записи (или в чтении), чтобы не допустить рассинхронизации данных между A и B. Клиент получает ошибку/недоступность, зато данные остаются согласованными везде, где вообще отвечают.
  - **AP-подход**: узел A принимает запись **несмотря на разрыв**, не дожидаясь B → сервис остаётся доступным, но теперь A и B физически хранят разные данные до момента, пока связь не восстановится и они не "сойдутся" (reconciliation/anti-entropy).
- Важная деталь для собеседования: CAP — это **не про постоянный режим работы** системы, а именно про поведение **в момент** network partition. Вне partition большинство систем и так дают и Consistency, и Availability одновременно — компромисс актуален только когда сеть реально разорвана.
- **PACELC** — расширение CAP, которое часто спрашивают следом: "**P**artition → **A**vailability или **C**onsistency, **e**lse (в нормальном режиме, без разрыва) → **L**atency или **C**onsistency". То есть даже без сетевого разрыва есть похожий trade-off: ждать подтверждения от всех реплик (сильная консистентность, но выше latency) или отвечать сразу с одной реплики (низкая latency, но можно отдать чуть устаревшие данные).

**Модели консистентности**
- **Strong consistency** — после успешной записи **любое** последующее чтение (с любого узла) обязательно видит новое значение. Дорого достигается (требует координации/подтверждения от реплик на каждой записи), пример — etcd, традиционная реляционная БД с одним primary.
- **Eventual consistency** — запись подтверждается сразу с одной реплики, а на остальные расходится асинхронно "со временем" — короткое окно, где разные клиенты могут увидеть разные (старое/новое) значения одного и того же объекта. Пример — DNS (изменение записи не видно всем мгновенно, а расходится по мере протухания кэшей), большинство NoSQL с настройками по умолчанию.
- **Causal consistency** — промежуточный вариант: строгий порядок гарантирован только для причинно-связанных операций (если B произошло "после и в ответ на" A — все увидят их в этом порядке), а для независимых друг от друга операций порядок не важен. Пример интуиции: комментарий-ответ никогда не может "прийти раньше" исходного поста, на который он отвечает, даже если остальные части системы eventual.

```go
// иллюстрация разницы: strong vs eventual при чтении сразу после записи

// strong consistency: read сразу после write гарантированно видит новое значение
db.Write(ctx, "user:1", "Alice")
v := db.Read(ctx, "user:1") // v == "Alice" — гарантированно

// eventual consistency: read сразу после write может ещё вернуть старое значение,
// если ушёл на реплику, до которой запись ещё не дошла
cache.Write(ctx, "user:1", "Alice")
v := cache.Read(ctx, "user:1") // v может быть "Alice" ИЛИ старое значение — зависит от того,
                                // на какую реплику попал именно этот read
```

**Идемпотентность**
- Повторное выполнение операции с теми же параметрами не меняет результат после первого раза.
- На практике — idempotency key (клиент передаёт уникальный ID операции, сервер дедуплицирует повторы), критично для retry-логики.
- Зачем это вообще нужно в распределённых системах: при сетевом сбое клиент **не знает**, дошёл ли его запрос до сервера и был ли обработан, или ответ просто потерялся по дороге обратно — единственный безопасный вариант в общем случае — повторить запрос, а идемпотентность гарантирует, что повтор не приведёт к двойному списанию денег/двойному заказу.

```go
// сервер: дедупликация по idempotency key — повторный запрос с тем же ключом
// возвращает результат первого выполнения, а не выполняется заново
func (s *PaymentService) Charge(ctx context.Context, key string, amount int64) (Result, error) {
    if cached, ok := s.store.Get(ctx, key); ok {
        return cached, nil // уже обработали этот запрос ранее — просто отдаём тот же результат
    }
    result, err := s.doCharge(ctx, amount)
    if err != nil {
        return Result{}, err
    }
    s.store.Set(ctx, key, result) // запоминаем результат под этим ключом (обычно с TTL)
    return result, nil
}

// клиент генерирует ключ один раз на логическую операцию (не на каждую попытку!)
// и переиспользует его при retry — так сервер понимает "это тот же самый запрос"
idempotencyKey := uuid.NewString()
for attempt := 0; attempt < 3; attempt++ {
    if err := chargeRequest(idempotencyKey, amount); err == nil {
        break
    }
}
```

**Ordering (порядок сообщений)**
- Гарантии порядка обычно только в рамках партиции/ключа (например, Kafka гарантирует порядок внутри partition, не across partitions).
- Для сохранения порядка по сущности — партиционировать по её ключу (например, `user_id`).

```go
// Kafka: сообщения с одним и тем же ключом всегда попадают в одну partition
// и обрабатываются одним consumer'ом строго в порядке отправки —
// а вот между РАЗНЫМИ ключами (разными partition) порядок не гарантирован вообще

producer.Send(&kafka.Message{
    Key:   []byte(orderID), // все события по одному orderID → одна и та же partition → строгий порядок
    Value: eventPayload,
})

// если ключ не задать (или использовать случайный) — Kafka размажет сообщения
// по всем partition round-robin, порядок между ними теряется полностью,
// зато параллелизм обработки будет выше — типичный trade-off "порядок vs throughput"
```

**Saga / Outbox** — см. раздел "Парадигмы и архитектура" выше (те же паттерны, здесь — с фокусом на то, что они решают проблему распределённых транзакций без 2PC, который плохо масштабируется и снижает доступность).

**Почему не 2PC (two-phase commit)**
- Классическое "правильное" решение для распределённой транзакции — 2PC: координатор спрашивает всех участников "готовы закоммитить?" (phase 1 prepare), и только если все ответили "да" — даёт команду "коммитьте" (phase 2 commit).
- Проблема — это **блокирующий** протокол: пока координатор не получил ответы от всех участников, все они держат локи на своих ресурсах и ждут. Если координатор падает между фазами — участники могут зависнуть в неопределённости надолго, снижая доступность всей системы. Плохо масштабируется на много участников/через ненадёжные сети (микросервисы, разные датацентры).
- Saga (компенсация вместо блокировки) и Outbox (атомарность через локальную транзакцию + асинхронный relay) — практические способы получить похожий результат (согласованность между сервисами), не держа глобальные локи и не завися от одного координатора, ценой более сложной логики отката и eventual (не мгновенной) консистентности между сервисами.
