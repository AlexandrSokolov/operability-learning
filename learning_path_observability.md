# Learning path: мониторинг, observability и надёжность (Java / Spring Boot)

**Фокус:** метрики и их показ → логи и трейсы → SLO → диагностика (метод, JVM, БД) → observability глубже → инфраструктура.
**Принцип:** этап — 3–4 шага, после него можно сказать «закрыто». Каждая тема — из одной книги, без дублей.
Темы, которых нет в книгах, помечены ⚠. У каждого шага указан план файла(ов) 📄 — он не статичен: файлы будут делиться
и переезжать по ходу работы.

> Номера глав `[PUR]` указаны по памяти; `[ObsEng]` и `[HPJP]` — по пересказу оглавления. Сверить с экземплярами.

## Книги

| Книга | Оценка | Этапы |
|---|---|---|
| `[PUR]` Prometheus: Up & Running, 2nd ed. (Pivotto, Brazil, 2023) | основа по Prometheus | 0, 1, 2, 11, справочники |
| `[Google]` Site Reliability Engineering (Google, 2016) | классика | 0, 5, 6, справочники |
| `[SRE-Java]` SRE with Java Microservices (Schneider, 2020) | классика; трейсинг устарел | 1, 2, 7, справочники |
| `[OTel]` Learning OpenTelemetry (Young, Parker, 2024) | основа по трейсингу | 3, 4, 11, справочники |
| `[TrJava]` Troubleshooting Java, 2nd ed. (Spilcă) | практика диагностики JVM | 3, 6, 8, справочники |
| `[HPJP]` High-Performance Java Persistence (Mihalcea) | классика по БД из Java | 7, 9, справочники |
| `[ObsEng]` Observability Engineering (Majors, Fong-Jones, Miranda; издание сверить) | концепции | 5, 10, справочники |
| `[OCNJ]` Optimizing Cloud Native Java, 2nd ed. (Evans, Gough) | **слабая для мониторинга и observability**: поверхностное перечисление без «почему»; взят только порядок тем | — |

## Папки

| Папка | Этапы | Файлов по плану |
|---|---|---|
| `1_Metrics_Fundamentals` | 0 | 15 (есть) |
| `2_Monitoring_in_Practice` | 0 (шаг 2), 1 | 6 |
| `3_Charting_and_Alerting` | 2 | 5 |
| `4_Observability` | 3, 4 | 8 |
| `5_SLO` | 5 | 3 |
| `6_Diagnosis_and_Failures` | 6 | 4 |
| `7_JVM_Diagnostics` | 7, 8 | 11 |
| `8_Database_Diagnostics` | 9 | 4 |
| `9_Observability_Advanced` | 10 | 4 |
| `10_Infrastructure` | 11 | 3 |

В каждой папке дополнительно лежат `todo_*.md` и `todo_Pitfalls_*.md` — сверить, что из них не вошло в файлы, и долить.

---

## ИТЕРАЦИЯ 1 — МЕТРИКИ И ИХ ПОКАЗ

### ЭТАП 0. ФУНДАМЕНТ МЕТРИК — ✅ пройден → `1_Metrics_Fundamentals`

- [x] Шаг 1. Metrics Fundamentals — типы метрик, функции, PromQL (`[PUR]` гл. 13–16).
  - 📄 `1.01`–`1.15` (есть)
- [x] Шаг 2. `[Google]` гл. 6 — golden signals, симптом vs причина, хвосты (p99).
  - 📄 `2_Monitoring_in_Practice/2.01_Monitoring_Overview.md`

### ЭТАП 1. КАК МЕТРИКА ПОПАДАЕТ ИЗ КОДА В PROMETHEUS → `2_Monitoring_in_Practice`

Логика этапа: метрики ты знаешь. Теперь путь метрики: код → Micrometer → серии → Prometheus.

- [ ] Шаг 3. `[PUR]` гл. 1 — What Is Prometheus? (быстро)
  - 📄 `2.02_Prometheus_Architecture.md`
  - части системы: client libraries, exporters, scraping, хранилище, правила, Alertmanager
  - pull-модель: Prometheus сам ходит за метриками
  - чем Prometheus не является: не для логов событий, не для точных подсчётов
- [ ] Шаг 4. `[SRE-Java]` гл. 2, первая часть — Micrometer
  - 📄 `2.03_Micrometer_Meters.md`
  - registries, создание метров, имена, common tags
  - Gauge, Counter, Timer: почему один Timer даёт несколько серий (`_count`, `_sum`, `_max`, `_bucket`)
  - Distribution Summary, Long Task Timer — долгие и зависшие операции
- [ ] Шаг 5. `[SRE-Java]` гл. 2, вторая часть — честная latency и цена метрик
  - 📄 `2.04_Percentiles_and_Histograms.md`, `2.05_Coordinated_Omission.md`, `2.06_Cardinality_and_Meter_Filters.md`
  - перцентили vs гистограммы: почему перцентили с разных подов нельзя складывать
  - coordinated omission — как latency врёт под нагрузкой
  - контроль стоимости, meter filters, кардинальность тегов

> **Итог этапа 1:** ты понимаешь, как устроен Prometheus и что Micrometer отдаёт ему за каждый метр в коде.

⚠ Нет в книгах: Micrometer в Spring Boot 3/4 — Observation API (`@Observed`), автоконфигурация actuator.
Источник — документация Spring и Micrometer.

### ЭТАП 2. ГРАФИКИ И АЛЕРТЫ → `3_Charting_and_Alerting`

Логика этапа: метрики есть. Теперь — показать их так, чтобы было видно проблему, и поднять тревогу, когда надо.

- [ ] Шаг 6. `[PUR]` гл. 6 — Dashboarding with Grafana
  - 📄 `3.01_Grafana_Dashboards.md`
  - datasource, панели: Time series, Stat, Table
  - template variables: один дашборд на много сервисов
  - как не сделать «стену графиков»
- [ ] Шаг 7. `[SRE-Java]` гл. 4, часть про графики
  - 📄 `3.02_Charting_Practices.md`
  - как рисовать ошибки и успехи, top-k
  - окно `rate()` для gauges, counters, timers
  - когда перестать делать дашборды
- [ ] Шаг 8. `[PUR]` гл. 17–18 — Recording Rules и Alerting — *когда* тревожить
  - 📄 `3.03_Recording_Rules.md`, `3.04_Alerting_Rules.md`
  - recording rules: заранее посчитанные запросы
  - alerting rules, `for`, лейблы и аннотации
  - что такое хороший алерт
- [ ] Шаг 9. `[PUR]` гл. 19 — Alertmanager — *кому и как* сообщить
  - 📄 `3.05_Alertmanager.md`
  - routing tree, receivers
  - группировка, silences, inhibition: глушить следствие, когда горит причина

> **Итог этапа 2:** ты строишь дашборд, по которому видна проблема, и цепочку «правило → алерт → нужный человек».

---

## ИТЕРАЦИЯ 2 — OBSERVABILITY: ЛОГИ И ТРЕЙСЫ

### ЭТАП 3. СИГНАЛЫ И КОНТЕКСТ → `4_Observability`

Логика этапа: метрики говорят, *что* тормозит, но не *в каком вызове*. Сначала логи как самостоятельный сигнал,
потом общий стандарт для всех сигналов.

- [ ] Шаг 10. `[TrJava]` гл. 4 — Making the most of logs
  - 📄 `4.01_Logs.md`
  - расследование по логам: исключения, кто вызвал метод, замер времени, многопоточность
  - уровни логирования и фреймворки
  - какие проблемы создаёт само логирование
- [ ] Шаг 11. `[OTel]` гл. 3 — OpenTelemetry Overview
  - 📄 `4.02_Signals_and_Context.md`, `4.03_Semantic_Conventions.md`
  - три сигнала и как они связаны
  - context layer: `traceparent` едет между сервисами
  - attributes и resources, semantic conventions (HTTP, SQL, messaging), OTLP
- [ ] Шаг 12. `[OTel]` гл. 4 — Architecture
  - 📄 `4.04_OTel_Architecture.md`
  - API vs SDK: зачем разделены
  - library instrumentation и ручная инструментация
  - пайплайн: приложение → Collector → бэкенды; разбор поиска тормозящего звена на demo

> **Итог этапа 3:** ты расследуешь по логам и понимаешь, как один trace ID связывает сигналы через сервисы.

⚠ Нет в книгах: structured logging, MDC, traceId в логах (Logback/Log4j2), сбор логов (Loki и аналоги).

### ЭТАП 4. ТРЕЙСИНГ НА ПРАКТИКЕ → `4_Observability`

Логика этапа: от идеи к инструментации: как трейсы получаются в Java, проходят через Kafka и не тонут в объёме.

- [ ] Шаг 13. `[OTel]` гл. 5 — Instrumenting Applications (без Browser/Mobile)
  - 📄 `4.05_Instrumentation.md`
  - Java-агент vs настройка SDK в коде
  - TracerProvider, MeterProvider, LoggerProvider, resources
  - свои spans и атрибуты, сколько — это слишком; как совмещать spans и метрики
- [ ] Шаг 14. `[OTel]` гл. 7 — только Queues, Service Buses, Async Workflows
  - 📄 `4.06_Async_Tracing_Kafka.md`
  - контекст в заголовках сообщений Kafka
  - span links vs parent-child при лаге между отправкой и обработкой
- [ ] Шаг 15. `[OTel]` гл. 8, выборочно
  - 📄 `4.07_Collector.md`, `4.08_Sampling.md`
  - Collector: что это и топологии (без Collector, локальный, пул)
  - head vs tail sampling: как сохранить все ошибки и медленные запросы
  - buffering и backpressure: чтобы телеметрия не тормозила приложение

> **Итог этапа 4:** ты прослеживаешь запрос через сервисы, БД и Kafka и понимаешь, как настроить sampling без
> потери важного.

⚠ Нет в книгах: выбор пути в Spring — OTel-агент, стартер OTel или нативный стартер Spring Boot 4 с Micrometer
Tracing; exemplars и переход «метрика → трейс → лог» в Grafana (частично — `[SRE-Java]` гл. 3 в справочниках).

---

## ИТЕРАЦИЯ 3 — НАДЁЖНОСТЬ КАК ЦЕЛЬ

### ЭТАП 5. SLO → `5_SLO`

Логика этапа: сначала договориться, *что считать плохим* (p99 > 300 мс, availability < 99.9%), и только потом искать,
*почему стало плохо*.

- [ ] Шаг 16. `[Google]` гл. 3 — Embracing Risk
  - 📄 `5.01_Error_Budget.md`
  - почему 100% надёжности — плохая цель
  - откуда берётся error budget
- [ ] Шаг 17. `[Google]` гл. 4 — Service Level Objectives
  - 📄 `5.02_SLI_SLO_SLA.md`
  - SLI (измеряемое число) → SLO (цель для него) → SLA (договор с последствиями)
  - как выбирать индикаторы и цели на практике
- [ ] Шаг 18. `[ObsEng]` гл. 12–13
  - 📄 `5.03_Burn_Rate_Alerts.md`
  - SLO вместо шумных пороговых алертов
  - burn rate: алерт по скорости расхода бюджета; скользящие окна, прогноз вперёд

> **Итог этапа 5:** ты умеешь задать SLO сервиса и алертить по расходу бюджета, а не по порогу.

---

## ИТЕРАЦИЯ 4 — ДИАГНОСТИКА

### ЭТАП 6. МЕТОД И МЕХАНИКА ОТКАЗОВ → `6_Diagnosis_and_Failures`

Логика этапа: как искать причину методом и как ломаются системы под нагрузкой.

- [ ] Шаг 19. `[Google]` гл. 12 — Effective Troubleshooting
  - 📄 `6.01_Troubleshooting_Method.md`
  - цикл: отчёт → триаж → осмотр → гипотеза → проверка
  - «Negative Results Are Magic»: отсекать слои
  - как заранее сделать систему удобной для поиска причин
- [ ] Шаг 20. `[Google]` гл. 21 — Handling Overload
  - 📄 `6.02_Overload.md`
  - почему RPS обманывает
  - лимиты по клиентам, троттлинг на стороне клиента, criticality
  - сигналы насыщения, нагрузка от самих соединений
- [ ] Шаг 21. `[Google]` гл. 22 — Addressing Cascading Failures
  - 📄 `6.03_Cascading_Failures.md`
  - исчерпание ресурсов: CPU, память, потоки, дескрипторы
  - load shedding, retry storms, deadlines
  - медленный старт и холодный кэш; что делать, когда каскад уже идёт
- [ ] Шаг 22. `[TrJava]` гл. 12.3 — системные сбои между сервисами
  - 📄 `6.04_Timeouts_and_Retries.md`
  - timeout mismatch: таймауты по цепочке не согласованы
  - retry storms глазами Java-сервиса

> **Итог этапа 6:** ты ищешь причину методом, а не наугад; узнаёшь перегрузку и начало каскада.

### ЭТАП 7. СИГНАЛЫ ЗДОРОВЬЯ JAVA-СЕРВИСА → `7_JVM_Diagnostics`

Логика этапа: какие внутренние сигналы показывают, во что упёрся Java-сервис, — до того как лезть внутрь процесса.

- [ ] Шаг 23. `[SRE-Java]` гл. 4 — «SLI for every Java microservice» (по сути — сигналы здоровья)
  - 📄 `7.01_JVM_Health_Signals.md`, `7.02_Universal_Scalability_Law.md`
  - errors, latency, GC pauses, heap, CPU, file descriptors, долгие задачи
  - Universal Scalability Law: почему больше потоков или подов иногда медленнее
- [ ] Шаг 24. `[HPJP]` гл. 2 — JDBC Connection Management
  - 📄 `7.03_Connection_Pool.md`
  - как устроен пул (HikariCP); размер пула через теорию очередей
  - метрики пула: acquisition time, lease time, wait count — как понять, что соединений не хватает
- [ ] Шаг 25. `[HPJP]` гл. 8 — Connection Management and Monitoring в Hibernate
  - 📄 `7.04_Hibernate_Connections.md`
  - когда Hibernate берёт и отдаёт соединение
  - Hibernate Statistics, перехват SQL (datasource-proxy, P6Spy)

> **Итог этапа 7:** по графикам ты видишь, во что упёрся сервис — GC, heap, CPU, дескрипторы, пул соединений.

### ЭТАП 8. JVM ИЗНУТРИ → `7_JVM_Diagnostics`

Логика этапа: сигнал показал симптом. Теперь — найти конкретное место внутри процесса.

- [ ] Шаг 26. `[TrJava]` гл. 5–6 — профилирование
  - 📄 `7.05_CPU_Profiling.md`, `7.06_SQL_via_Profiler.md`
  - VisualVM: CPU, память, утечки
  - sampling vs профилирование: какой код выполняется и сколько раз
  - какие SQL-запросы реально выполняет приложение (включая сгенерированные фреймворком)
- [ ] Шаг 27. `[TrJava]` гл. 7–8 — потоки и блокировки
  - 📄 `7.07_Thread_Locks.md`, `7.08_Thread_Dumps.md`
  - мониторинг потоков, анализ блокировок и ожидающих потоков
  - deadlock: как снять и читать thread dump
- [ ] Шаг 28. `[TrJava]` гл. 9–10 — память
  - 📄 `7.09_Memory_Allocation.md`, `7.10_Heap_Dumps.md`
  - профилирование аллокаций
  - heap dump: как получить (в т. ч. автоматически при OOM), как читать, OQL
- [ ] Шаг 29. `[TrJava]` гл. 11 — GC-логи
  - 📄 `7.11_GC_Logs.md`
  - как включить и хранить
  - паузы GC, утечка по heap, нехватка памяти по full GC; параллелизм GC

> **Итог этапа 8:** ты доходишь от «сервис тормозит» до метода, блокировки или утечки; читаешь thread dump,
> heap dump и GC-лог.

⚠ Нет в книгах: профилирование в проде на постоянной основе — JFR как рабочий инструмент, async-profiler,
continuous profiling (Pyroscope). `[TrJava]` даёт профилирование через VisualVM.

### ЭТАП 9. БАЗА ДАННЫХ → `8_Database_Diagnostics`

Логика этапа: самые частые причины тормозов — долгие транзакции, блокировки в БД и лишние запросы от Hibernate.

- [ ] Шаг 30. `[HPJP]` гл. 6 — Transactions
  - 📄 `8.01_Isolation_and_Anomalies.md`, `8.02_Transaction_Boundaries.md`
  - 2PL vs MVCC, аномалии (lost update, write skew и др.), уровни изоляции
  - границы транзакций: почему REST-вызов внутри `@Transactional` держит соединение и блокировки
- [ ] Шаг 31. `[HPJP]` гл. 14 — Fetching
  - 📄 `8.03_N_plus_1_and_OSIV.md`
  - N+1, LAZY vs EAGER, JOIN FETCH
  - Open Session in View: соединение открыто на весь HTTP-запрос
- [ ] Шаг 32. `[HPJP]` гл. 16 — Concurrency Control
  - 📄 `8.04_Locking_and_Deadlocks.md`
  - optimistic locking (`@Version`), pessimistic locks, lock timeout
  - как блокировки превращаются в ожидания и deadlock'и

> **Итог этапа 9:** ты находишь долгие транзакции, N+1, OSIV и deadlock'и в БД.

---

## ИТЕРАЦИЯ 5 — OBSERVABILITY ГЛУБЖЕ

### ЭТАП 10. ПРЕДЕЛЫ МЕТРИК И WIDE EVENTS → `9_Observability_Advanced`

Логика этапа: где кончаются метрики и дашборды и почему события с полным контекстом идут дальше.

- [ ] Шаг 33. `[ObsEng]` гл. 1–2
  - 📄 `9.01_High_Cardinality.md`
  - высокая кардинальность и размерность
  - отладка через исследование данных, а не через готовые дашборды
- [ ] Шаг 34. `[ObsEng]` гл. 5–6
  - 📄 `9.02_Wide_Events.md`
  - wide events: почему агрегированные метрики теряют контекст
  - трейсы как связанные события
- [ ] Шаг 35. `[ObsEng]` гл. 8
  - 📄 `9.03_Core_Analysis_Loop.md`
  - core analysis loop: системный поиск по данным
- [ ] Шаг 36. `[ObsEng]` гл. 17
  - 📄 `9.04_Sampling_Strategies.md`
  - стратегии sampling: dynamic, key-based, head и tail

> **Итог этапа 10:** ты понимаешь пределы метрик и как события с полным контекстом закрывают «неизвестные
> неизвестные».

---

## ИТЕРАЦИЯ 6 — ИНФРАСТРУКТУРА

### ЭТАП 11. ГДЕ ВСЁ ЭТО ЗАПУСКАЕТСЯ → `10_Infrastructure`

Логика этапа: как поднять стек наблюдения рядом с сервисом — локально и в кластере.

- [ ] Шаг 37. Docker Compose — локальный стек: сервис + Prometheus + Grafana + Collector
  - 📄 `10.01_Docker_Compose_Stack.md`
- [ ] Шаг 38. `[PUR]` гл. 9 — Prometheus в контейнерах и Kubernetes
  - 📄 `10.02_Prometheus_in_Kubernetes.md`
- [ ] Шаг 39. `[OTel]` гл. 7, остаток — Collector в контейнерах и Kubernetes, metamonitoring
  - 📄 `10.03_Collector_in_Kubernetes.md`

> **Итог этапа 11:** ты поднимаешь стек наблюдения локально и понимаешь, как он живёт в Kubernetes.

⚠ Нет в книгах: Docker Compose. Источник — документация Docker.

---

## СПРАВОЧНИКИ (открывать под задачу)

- `[PUR]` гл. 4 — exposition format: что Micrometer отдаёт на `/metrics`
- `[PUR]` гл. 8 — service discovery и relabeling: откуда Prometheus знает адреса целей
- `[SRE-Java]` гл. 3 — стратегии sampling, их влияние на поиск аномалий, корреляция «метрика → трейс»
- `[SRE-Java]` гл. 7 — traffic management: JSQ, hedge requests, adaptive concurrency, circuit breakers
- `[TrJava]` гл. 12.1–12.2 — trace ID между сервисами, несовпадение версий сериализации
- `[TrJava]` гл. 13 — согласованность данных и транзакций между сервисами
- `[HPJP]` гл. 1 — latency vs throughput, масштабирование БД
- `[HPJP]` гл. 12 — порядок flush в Hibernate: неожиданные deadlock'и
- `[Google]` гл. 20 — subsetting пулов соединений
- `[OTel]` гл. 8 целиком — OTTL, безопасность, стоимость телеметрии
- `[ObsEng]` гл. 16, 18 — хранение, пайплайны