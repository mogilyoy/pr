## Промышленная разработка

- **Bootstrap / DI**: ручная сборка зависимостей через конструкторы `New…`, зависимости через интерфейсы, композиция вместо наследования, границы пакетов (`internal/`, `cmd/`), минимальный composition root в `main`.
- **REST. Контракт и совместимость**: OpenAPI-спецификация как источник истины, правила обратно-совместимых изменений, кодогенерация DTO/клиентов (по процессу команды), проверка контракта в CI.
- **Конфигурация**: конфиг из env/flags в config struct, валидация при старте, разделение окружений (dev/stage/prod), безопасная работа с секретами (не логировать, не хардкодить).
- **HTTP/REST. Архитектура**: роутинг, версионирование API, структура handler/service/repo слоёв; единый формат ошибок (error response), маппинг доменных ошибок в HTTP-коды; таймауты на входе/выходе, лимиты на body, защита от долгих запросов.
- **HTTP/REST. Middleware и безопасность**: middleware chain — authn/authz, request-id, CORS, rate limiting (базово); безопасная работа с входными данными — валидация, защита от инъекций, секреты в логах.
- **Graceful shutdown**: SIGTERM, остановка HTTP-сервера, закрытие пулов/воркеров.
- **Тестирование**: unit — table-driven, httptest для HTTP слоя, фейки через интерфейсы; integration (по процессу команды) — БД/ClickHouse/внешние сервисы, тестовые фикстуры; `go test -race` и что делать при обнаружении race.
- **Observability**: structured logs, уровни, корреляция request-id/trace-id; "правильные" поля (latency, status, method, path), не логировать секреты; метрики (RED/USE), настройка алертов, дашборды.
- **CI/CD и качество**: локальные quality gates — gofmt, go test, go vet, линтеры; понимание пайплайна (сборка артефакта/образа, версии, деплой, откат); возможность самостоятельной настройки CI/CD.

---

## Шпаргалки

### 1. Bootstrap / DI

- **Composition root** — единственное место в программе (обычно `main.go`), где собираются вместе все конкретные реализации: создаётся подключение к БД, из него — репозитории, из репозиториев — сервисы, из сервисов — HTTP-хендлеры. Везде выше по цепочке (в сервисах, хендлерах) используются только интерфейсы — конкретные типы им не известны.
- В Go нет DI-контейнеров "из коробки" (как Spring в Java) — ручная сборка через конструкторы `New...(deps)` считается идиоматичной: явно видно все зависимости, ничего не собирается магией через рефлексию/аннотации. DI-фреймворки (`google/wire`, `uber/fx`) существуют, но многие команды сознательно обходятся без них ради простоты и явности.
- `internal/` — специальный Go-механизм: пакеты внутри `internal/` можно импортировать только из кода, находящегося **внутри того же родительского дерева каталогов**, что и сам `internal/` — компилятор проверяет это, а не просто соглашение по неймингу. Так помечают детали реализации, которые не должны использоваться другими модулями.
- `cmd/` — соглашение (не механизм языка) для нескольких независимых точек входа `main` в одном репозитории (например, `cmd/api`, `cmd/worker`, `cmd/migrate`), каждая — тонкий composition root поверх общих пакетов.

```
myservice/
├── cmd/
│   ├── api/main.go       // точка входа HTTP API
│   └── worker/main.go    // точка входа фонового воркера
├── internal/
│   ├── user/
│   │   ├── service.go    // бизнес-логика
│   │   ├── repository.go // интерфейс UserRepository
│   │   └── postgres.go   // реализация репозитория поверх Postgres
│   └── httpapi/
│       └── handler.go
└── go.mod
```

```go
// cmd/api/main.go — composition root: единственное место, где всё "склеивается"
func main() {
    cfg := loadConfig()

    db, err := sql.Open("pgx", cfg.DatabaseURL)
    if err != nil {
        log.Fatal(err)
    }

    userRepo := postgres.NewUserRepository(db)     // конкретная реализация
    userService := user.NewService(userRepo)        // сервис знает только интерфейс UserRepository
    handler := httpapi.NewHandler(userService)       // хендлер знает только интерфейс UserService

    http.ListenAndServe(":8080", handler)
}

// internal/user/service.go — сервис не знает про Postgres вообще
type Repository interface {
    FindByID(ctx context.Context, id string) (User, error)
}

type Service struct{ repo Repository }

func NewService(repo Repository) *Service { return &Service{repo: repo} }
```

---

### 2. REST. Контракт и совместимость

- Базовые принципы (что такое breaking/non-breaking изменение, зачем нужен контракт) разобраны в шпаргалке "Фундаментальные знания" (раздел HTTP/REST). Здесь — именно **процесс**: как контракт живёт в промышленной разработке.
- **Контракт-first**: сначала пишется/правится OpenAPI-спецификация (обычно в отдельном репозитории или папке `api/`), затем из неё кодогенерацией получаются серверные заглушки (интерфейсы хендлеров) и/или клиенты — а не наоборот (когда спецификацию пишут постфактум по уже готовому коду, и она быстро расходится с реальностью).
- **Кодогенерация** (`oapi-codegen`, `swagger-codegen`, `protoc` для gRPC) убирает ручное дублирование DTO/клиентского кода и синхронизирует их с контрактом автоматически при каждой генерации.
- **Проверка контракта в CI**: линтер спецификации (валидность самого OpenAPI-документа) + diff-проверка на breaking changes относительно предыдущей версии контракта (например, `oasdiff`) — не даёт смержить PR, который тихо ломает совместимость.

```yaml
# api/openapi.yaml — источник истины
paths:
  /users/{id}:
    get:
      operationId: getUser
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
```

```bash
# генерация Go-типов и интерфейса сервера из спецификации
oapi-codegen -generate types,server -o internal/httpapi/generated.go api/openapi.yaml

# шаг в CI: убедиться, что новый контракт не ломает совместимость со старым
oasdiff breaking api/openapi.yaml.old api/openapi.yaml
# ненулевой exit code при найденных breaking changes — падает CI, PR нельзя смержить
```

---

### 3. Конфигурация

- Конфигурация приходит из env-переменных и/или флагов запуска, парсится в типизированную `Config`-структуру **один раз при старте**, а не читается из `os.Getenv` россыпью по всему коду — так весь список настроек виден в одном месте, и опечатка в имени переменной окружения ловится сразу, а не превращается в тихий баг в рантайме.
- **Валидация при старте** ("fail fast") — приложение должно упасть с понятной ошибкой сразу при запуске, если конфиг невалиден (не хватает обязательного значения, порт вне диапазона), а не через полчаса работы в проде на первом запросе, который коснётся этой настройки.
- **Разделение окружений** — одна и та же кодовая база конфигурируется по-разному под dev/stage/prod через разные значения env-переменных (или разные `.env`-файлы для локальной разработки), а не через `if env == "prod"` разбросанные по коду.
- **Секреты** — никогда не хардкодить в коде и не логировать целиком; передаются через env/secret-manager (Vault, K8s Secrets, AWS Secrets Manager), из логов исключаются явно (маскирование/редакция полей вроде `password`, `token`, `api_key`).

```go
type Config struct {
    Port        int    `env:"PORT" envDefault:"8080"`
    DatabaseURL string `env:"DATABASE_URL,required"`
    LogLevel    string `env:"LOG_LEVEL" envDefault:"info"`
}

func LoadConfig() (*Config, error) {
    var cfg Config
    if err := env.Parse(&cfg); err != nil { // например, github.com/caarlos0/env
        return nil, fmt.Errorf("parse config: %w", err)
    }
    if cfg.Port < 1 || cfg.Port > 65535 {
        return nil, fmt.Errorf("invalid port: %d", cfg.Port) // fail fast — ошибка конфига видна сразу при старте
    }
    return &cfg, nil
}

func main() {
    cfg, err := LoadConfig()
    if err != nil {
        log.Fatal(err) // приложение не поднимется с плохим конфигом — лучше сразу, чем потом в проде
    }
    // ...
}
```

```go
// маскирование секретов в логах — не полагаться на "не забыть не залогировать",
// а сделать так, чтобы структура сама не могла случайно "утечь" в лог целиком
type Config struct {
    DatabaseURL string `env:"DATABASE_URL"`
}

func (c Config) String() string { // переопределяем Stringer — fmt/логгер будет использовать эту версию
    return "Config{DatabaseURL: [REDACTED]}"
}
```

---

### 4. HTTP/REST. Архитектура

- Типовая слоистая структура: **handler** (парсинг HTTP-запроса, вызов сервиса, формирование HTTP-ответа) → **service** (бизнес-логика, не знает про HTTP) → **repository** (доступ к данным, не знает про бизнес-правила). Каждый слой зависит только от интерфейса слоя ниже (см. Dependency Inversion в шпаргалке "Парадигмы и архитектура").
- **Версионирование API** и **единый формат ошибок** — детально разобраны в шпаргалке "Фундаментальные знания" (раздел HTTP/REST); здесь — как это реализуется технически в Go-коде: маппинг доменных ошибок сервиса в HTTP-коды делается в одном месте (обычно в handler или в общей error-handling функции), а не условиями, разбросанными по каждому хендлеру отдельно.
- **Таймауты и лимиты** защищают сервер от "медленных" или злонамеренных клиентов: `ReadTimeout`/`WriteTimeout`/`IdleTimeout` на уровне `http.Server`, `http.MaxBytesReader` — ограничение размера тела запроса (защита от чрезмерно больших payload, которые можно использовать для DoS через память).

```go
// handler — знает про HTTP, не знает про SQL
type UserHandler struct{ svc UserService }

func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id")

    user, err := h.svc.GetByID(r.Context(), id)
    if err != nil {
        writeError(w, err) // маппинг доменной ошибки в HTTP-код — в одном месте
        return
    }
    json.NewEncoder(w).Encode(user)
}

// единая функция маппинга доменных ошибок в HTTP-ответ
func writeError(w http.ResponseWriter, err error) {
    var status int
    switch {
    case errors.Is(err, ErrNotFound):
        status = http.StatusNotFound
    case errors.Is(err, ErrInvalidInput):
        status = http.StatusUnprocessableEntity
    default:
        status = http.StatusInternalServerError
    }
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(map[string]string{"code": err.Error()})
}
```

```go
// защита сервера от медленных клиентов и слишком больших запросов
srv := &http.Server{
    Addr:         ":8080",
    Handler:      mux,
    ReadTimeout:  5 * time.Second,  // максимум на чтение запроса целиком
    WriteTimeout: 10 * time.Second, // максимум на запись ответа
    IdleTimeout:  120 * time.Second,
}

func uploadHandler(w http.ResponseWriter, r *http.Request) {
    r.Body = http.MaxBytesReader(w, r.Body, 10<<20) // не более 10 MB — иначе Read вернёт ошибку
    // ...
}
```

---

### 5. HTTP/REST. Middleware и безопасность

- **Middleware chain** — цепочка оборачивающих друг друга обработчиков (см. паттерн Decorator в шпаргалке "Парадигмы и архитектура"): каждый решает одну сквозную задачу (аутентификация, логирование, CORS) и передаёт управление следующему. Порядок в цепочке важен: например, `request-id` должен ставиться раньше логирования, чтобы логи уже содержали этот ID.
- **authn/authz** — authentication (кто ты) обычно отдельный middleware от authorization (что тебе можно) — первый достаёт/проверяет токен и кладёт данные пользователя в `context`, второй читает их из контекста и решает, пускать ли на конкретный ресурс.
- **request-id** — генерируется на входе (или берётся из заголовка, если запрос уже пришёл с ним от вышестоящего сервиса), прокидывается через `context` и логи всего запроса — позволяет найти в логах все записи, относящиеся к одному конкретному запросу, даже если он прошёл через несколько сервисов.
- **Защита от инъекций** — на уровне практики это в первую очередь **параметризованные запросы** к БД (`$1`, `$2` в `database/sql`, не конкатенация строк с пользовательским вводом) — конкатенация строк для SQL-запроса — прямой путь к SQL-инъекции.
- **CORS** — принцип и заголовки подробно разобраны в шпаргалке "Фундаментальные знания" (раздел Security); здесь это просто ещё один middleware в общей цепочке, который должен отработать раньше самого хендлера.
- **Rate limiting** — ограничение количества запросов от одного клиента/IP/API-ключа в единицу времени, чтобы один "шумный" клиент не съел ресурсы сервиса для остальных; на уровне механики — тот же token bucket (`golang.org/x/time/rate`), что разобран в шпаргалке "Фундаментальные знания" (раздел Backpressure), только применённый как middleware на входе HTTP-сервера, с отдельным лимитером на каждого клиента.

```go
// rate limiting: отдельный лимитер на каждый IP, чтобы один клиент не влиял на лимиты остальных
type ipLimiter struct {
    mu       sync.Mutex
    limiters map[string]*rate.Limiter
}

func (l *ipLimiter) get(ip string) *rate.Limiter {
    l.mu.Lock()
    defer l.mu.Unlock()
    if lim, ok := l.limiters[ip]; ok {
        return lim
    }
    lim := rate.NewLimiter(rate.Limit(5), 10) // 5 запросов/сек, burst 10, на каждый IP отдельно
    l.limiters[ip] = lim
    return lim
}

func rateLimitMiddleware(limiters *ipLimiter, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ip := r.RemoteAddr
        if !limiters.get(ip).Allow() { // Allow() — неблокирующая проверка "есть ли токен прямо сейчас"
            http.Error(w, "too many requests", http.StatusTooManyRequests)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

```go
type ctxKey string

const requestIDKey ctxKey = "request_id"

func requestIDMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        reqID := r.Header.Get("X-Request-ID")
        if reqID == "" {
            reqID = uuid.NewString()
        }
        ctx := context.WithValue(r.Context(), requestIDKey, reqID)
        w.Header().Set("X-Request-ID", reqID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        userID, err := verifyToken(r.Header.Get("Authorization")) // authentication — кто ты
        if err != nil {
            http.Error(w, "unauthorized", http.StatusUnauthorized)
            return
        }
        ctx := context.WithValue(r.Context(), userIDKey, userID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// порядок цепочки важен: request-id — снаружи всех, чтобы логи любого следующего слоя его видели
handler := requestIDMiddleware(authMiddleware(mux))
```

```go
// защита от SQL-инъекции: параметризованный запрос, НЕ конкатенация строк
// плохо:
query := "SELECT * FROM users WHERE name = '" + userInput + "'" // userInput = "'; DROP TABLE users; --"

// хорошо: плейсхолдер $1, значение передаётся отдельно, драйвер сам экранирует
rows, err := db.QueryContext(ctx, "SELECT * FROM users WHERE name = $1", userInput)
```

```go
// секреты не должны попадать в логи запросов — явно исключаем чувствительные заголовки
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        headers := r.Header.Clone()
        headers.Del("Authorization") // не логируем токен целиком
        headers.Del("Cookie")
        log.Printf("request: %s %s headers=%v", r.Method, r.URL.Path, headers)
        next.ServeHTTP(w, r)
    })
}
```

---

### 6. Graceful shutdown

- Базовый паттерн (перехват сигнала через `signal.NotifyContext` + `srv.Shutdown(ctx)`) разобран в шпаргалке "Golang" (раздел Concurrency). Здесь — расширение на **весь сервис целиком**, а не только HTTP-сервер: в реальном сервисе обычно нужно согласованно остановить несколько компонентов (HTTP-сервер, воркер-пул, соединения с БД/брокером) в правильном порядке.
- Правильный порядок остановки: сначала перестать **принимать новую работу** (закрыть HTTP-listener/остановить чтение из очереди), затем **дождаться** завершения уже начатой работы (с ограничением по времени — не ждать вечно), и только потом закрыть общие ресурсы (пул БД, соединение с брокером), которые эта работа использует.

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()

    db, _ := sql.Open("pgx", dsn)
    jobs := make(chan Job, 100)

    srv := &http.Server{Addr: ":8080", Handler: buildHandler(jobs)}
    go srv.ListenAndServe()

    var wg sync.WaitGroup
    for i := 0; i < 5; i++ { // воркер-пул, обрабатывающий jobs параллельно с HTTP-сервером
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs {
                process(job)
            }
        }()
    }

    <-ctx.Done() // дождались SIGTERM

    // 1. перестать принимать новые HTTP-запросы, но доработать уже начатые
    shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    srv.Shutdown(shutdownCtx)

    // 2. перестать принимать новые задачи в воркер-пул и дождаться уже взятых в работу
    close(jobs)
    wg.Wait()

    // 3. только теперь закрыть общие ресурсы — воркеры и HTTP-хендлеры больше их не используют
    db.Close()
}
```

---

### 7. Тестирование

- **Unit-тесты, table-driven** — идиоматичный в Go способ покрыть много входных/выходных комбинаций одной тестовой функцией: таблица case'ов + цикл `t.Run` по ним, вместо копипасты похожих тестовых функций.
- **httptest** — тестирование HTTP-слоя без реального сетевого сокета: `httptest.NewRecorder()` подставляется вместо `http.ResponseWriter` для юнит-теста одного хендлера, `httptest.NewServer` поднимает реальный (но локальный, in-memory) сервер для более интеграционных сценариев.
- **Фейки через интерфейсы** — благодаря тому, что зависимости в Go-коде принято выражать интерфейсами (см. Dependency Inversion), для теста легко подставить простую in-memory реализацию репозитория вместо реальной БД, без библиотек для мокирования.
- **Integration-тесты** — проверяют взаимодействие с реальными внешними системами (БД, ClickHouse, брокер) — обычно через `testcontainers` (поднять реальный Postgres/Kafka в Docker на время теста) или staging-окружение, конкретный подход — по процессу команды.
- **`go test -race`** — обязателен для тестов конкурентного кода; при обнаружении гонки — не подавлять её (не убирать `-race` из CI), а найти незащищённый общий доступ и добавить синхронизацию (`Mutex`, канал, атомарную операцию).

```go
// table-driven unit-тест
func TestCalculateDiscount(t *testing.T) {
    tests := []struct {
        name     string
        price    float64
        percent  float64
        expected float64
    }{
        {"no discount", 100, 0, 100},
        {"10 percent", 100, 10, 90},
        {"full discount", 100, 100, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := CalculateDiscount(tt.price, tt.percent)
            if got != tt.expected {
                t.Errorf("got %v, want %v", got, tt.expected)
            }
        })
    }
}

// httptest — юнит-тест одного хендлера без реального сервера/сети
func TestGetUserHandler(t *testing.T) {
    handler := NewUserHandler(&fakeUserService{user: User{ID: "1", Name: "Alice"}})

    req := httptest.NewRequest(http.MethodGet, "/users/1", nil)
    rec := httptest.NewRecorder()

    handler.GetUser(rec, req)

    if rec.Code != http.StatusOK {
        t.Errorf("got status %d, want 200", rec.Code)
    }
}

// фейк вместо реальной реализации — обычная struct, реализующая тот же интерфейс
type fakeUserService struct{ user User }

func (f *fakeUserService) GetByID(ctx context.Context, id string) (User, error) {
    return f.user, nil
}
```

```go
// integration-тест с реальной БД в Docker-контейнере (testcontainers-go)
func TestUserRepository_Integration(t *testing.T) {
    if testing.Short() {
        t.Skip("skipping integration test") // go test -short пропустит такие тесты
    }
    ctx := context.Background()
    container, _ := postgres.RunContainer(ctx, testcontainers.WithImage("postgres:16"))
    defer container.Terminate(ctx)

    db := connectTo(container)
    repo := NewUserRepository(db)

    err := repo.Save(ctx, User{ID: "1", Name: "Alice"})
    // ... проверки на реальной БД, не на фейке
}
```

---

### 8. Observability

- **Структурированные логи** — детально про формат/поля разобрано в шпаргалке "Golang" (раздел `slog`); здесь — про **корреляцию**: request-id (в рамках одного сервиса) и trace-id (сквозной ID через цепочку из нескольких сервисов, часть OpenTelemetry) должны попадать в **каждую** строку лога этого запроса, чтобы по одному ID можно было собрать полную картину происходившего.
- **"Правильные" поля** — минимальный практичный набор для HTTP-запроса: `method`, `path`, `status`, `latency`, `request_id` — этого обычно достаточно, чтобы по логам понять, что и где пошло не так, без избыточного шума. Секреты (токены, пароли, PII) — никогда не логировать целиком.
- **RED-метод** — для **сервисов, обрабатывающих запросы** (API, микросервисы): **R**ate (сколько запросов в секунду), **E**rrors (какая доля из них с ошибкой), **D**uration (сколько времени занимает обработка, обычно перцентили p50/p95/p99).
- **USE-метод** — для **ресурсов** (CPU, диск, память, соединения): **U**tilization (насколько ресурс занят), **S**aturation (насколько велика очередь на этот ресурс — "сколько ждут"), **E**rrors (ошибки на уровне ресурса, например отказ диска). RED — про то, что видит пользователь сервиса; USE — про то, что видит инфраструктура под сервисом.
- **Дашборды** — визуализация метрик поверх Grafana (или аналога) поверх Prometheus/VictoriaMetrics: обычно один дашборд на сервис с RED-метриками (графики rate/errors/latency-перцентилей) плюс отдельный инфраструктурный дашборд с USE-метриками по подлежащим ресурсам (CPU/память/диск пода). Смысл дашборда — за 10 секунд визуально понять "сервис жив/деградирует/умирает", не читая сырые логи; алерты — то же самое, но не требующее постоянного присутствия человека перед графиком.

```go
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        reqID := r.Context().Value(requestIDKey)

        rec := &statusRecorder{ResponseWriter: w, status: 200}
        next.ServeHTTP(rec, r)

        slog.Info("request handled",
            "request_id", reqID,
            "method", r.Method,
            "path", r.URL.Path,
            "status", rec.status,
            "latency_ms", time.Since(start).Milliseconds(),
        ) // ровно тот минимальный практичный набор полей для быстрой диагностики
    })
}
```

```yaml
# пример alert-правила (Prometheus/VictoriaMetrics) — RED-метод: Errors
- alert: HighErrorRate
  expr: |
    sum(rate(http_requests_total{status=~"5.."}[5m]))
    /
    sum(rate(http_requests_total[5m])) > 0.05
  for: 5m
  annotations:
    summary: "Доля 5xx-ответов выше 5% за последние 5 минут"
```

---

### 9. CI/CD и качество

- **Локальные quality gates** — набор быстрых проверок, которые разработчик может (и должен) прогонять до пуша: `gofmt`/`goimports` (форматирование — единый стиль без споров в code review), `go vet` (статический анализ на подозрительные конструкции), `go test` (тесты не сломаны), линтеры (`golangci-lint` — объединяет десятки линтеров в один прогон).
- Эти же проверки дублируются в CI как обязательный gate перед merge — не полагаться только на "разработчик проверил локально".
- **Понимание пайплайна**: сборка артефакта (бинарник или Docker-образ) → публикация в registry с версией/тегом → деплой на окружение (обычно через оркестратор — K8s/GitOps, см. шпаргалку "Инфраструктура") → возможность отката на предыдущую версию артефакта, если что-то пошло не так после деплоя.

```makefile
# Makefile — те же quality gates, что и в CI, доступны локально одной командой
.PHONY: lint test check

lint:
	gofmt -l .
	go vet ./...
	golangci-lint run

test:
	go test -race -cover ./...

check: lint test
```

```yaml
# .github/workflows/ci.yml — упрощённый пример пайплайна
name: CI
on: [push, pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.22' }
      - run: gofmt -l . | tee /dev/stderr | (! read)  # падает, если gofmt нашёл неотформатированные файлы
      - run: go vet ./...
      - run: golangci-lint run
      - run: go test -race -cover ./...

  build-and-push:
    needs: quality # деплой только после успешного прохождения quality gates
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t registry.example.com/myservice:${{ github.sha }} .
      - run: docker push registry.example.com/myservice:${{ github.sha }} # версия — по SHA коммита, воспроизводимо
```
