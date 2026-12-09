# Learning path: мониторинг и observability (Java / Spring Boot)

**Фокус:** метрики JVM-сервиса → трейсинг и связка сигналов → поиск причины и отказы.
**Принцип:** первый проход без дублей — каждая тема из одной книги. Повторы из других книг — во второй итерации.

**Книги:**
- `[Google]` Site Reliability Engineering (Google, 2016)
- `[OCNJ]` Optimizing Cloud Native Java, 2nd ed. (Evans, Gough)
- `[SRE-Java]` SRE with Java Microservices (Schneider, 2020)
- `[OTel]` Learning OpenTelemetry (Young, Parker, 2024)
- `[ObsEng]` Observability Engineering (Majors, Fong-Jones, Miranda) — только итерация 2
- `[PUR]` Prometheus: Up & Running, 2nd ed. — пройдена через Metrics Fundamentals, дальше только справочник

---

## ИТЕРАЦИЯ 1 — ПОЛНАЯ КАРТИНА

### ЭТАП 1. МОНИТОРИНГ JVM-СЕРВИСА (что мерить, как снять в Java, как читать и когда алертить)

- [ ] Шаг 1. `[Google]` гл. 6 — Monitoring Distributed Systems: four golden signals, симптом vs причина, хвосты (p99).
- [ ] Шаг 2. `[OCNJ]` гл. 10 — Introduction to Observability: три сигнала + профилирование, антипаттерны, типовые сбои.
- [ ] Шаг 3. `[OCNJ]` гл. 11, разделы Micrometer и Prometheus: meters, registries, timers, filters, runtime-метрики.
- [ ] Шаг 4. `[SRE-Java]` гл. 4 — Charting and Alerting (без Forecasting): окно `rate()`, дашборды, чек-лист JVM SLI,
  Universal Scalability Law.

> **Итог этапа 1:** ты понимаешь, как инструментировать Spring Boot-сервис через Micrometer, что выводить на дашборд и по
> каким симптомам алертить; по графикам видишь, во что упёрся сервис — GC, heap, CPU или хвосты.

### ЭТАП 2. ТРЕЙСИНГ И СВЯЗКА СИГНАЛОВ (REST → сервис → Kafka → БД)

- [ ] Шаг 5. `[OCNJ]` гл. 11, разделы OpenTelemetry: OTLP, Collector, ручной и автоматический tracing, sampling, метрики
  и логи OTel.
- [ ] Шаг 6. `[OTel]` гл. 7, только раздел «Queues, Service Buses, and Other Async Workflows»: контекст в заголовках
  сообщений, span links vs parent-child.

> **Итог этапа 2:** ты понимаешь, как один запрос прослеживается через цепочку сервисов и через Kafka, и как связаны
> метрика, трейс и лог.

### ЭТАП 3. ДИАГНОСТИКА И ОТКАЗЫ

- [ ] Шаг 7. `[Google]` гл. 12 — Effective Troubleshooting.
- [ ] Шаг 8. `[Google]` гл. 21 — Handling Overload.
- [ ] Шаг 9. `[Google]` гл. 22 — Addressing Cascading Failures.

> **Итог этапа 3:** ты ищешь причину методом, а не наугад; узнаёшь перегрузку и начало каскадного отказа и знаешь, как
> его остановить.

---

## ИТЕРАЦИЯ 2 — ТЕ ЖЕ ТЕМЫ С ДРУГОЙ СТОРОНЫ

### ЭТАП 4. МЕТРИКИ ГЛУБЖЕ И SLO

- [ ] Шаг 10. `[SRE-Java]` гл. 2 — Application Metrics.
- [ ] Шаг 11. `[Google]` гл. 4 — Service Level Objectives.
- [ ] Шаг 12. `[ObsEng]` гл. 12–13 — SLO и алерты по burn rate.

> **Итог этапа 4:** ты умеешь задать SLO и алертить по расходу бюджета ошибок; знаешь, где Micrometer может врать о
> latency.

### ЭТАП 5. ТРЕЙСИНГ И СОБЫТИЯ ГЛУБЖЕ

- [ ] Шаг 13. `[OTel]` гл. 3, 4, 5 (без Browser/Mobile).
- [ ] Шаг 14. `[OTel]` гл. 8 выборочно — топологии Collector, head vs tail sampling, backpressure.
- [ ] Шаг 15. `[ObsEng]` гл. 5–6 — wide events, трейсы из событий.

> **Итог этапа 5:** ты умеешь спроектировать телеметрию сервиса — атрибуты и sampling.

### ЭТАП 6. ПРОФИЛИРОВАНИЕ

- [ ] Шаг 16. `[OCNJ]` гл. 12 — Profiling.

> **Итог этапа 6:** ты умеешь дойти от «сервис тормозит» до конкретного метода.

---

## СПРАВОЧНИКИ (открывать под задачу)

- `[PUR]` гл. 6, 17, 18 — Grafana, recording rules, alerting
- `[SRE-Java]` гл. 3, 7 — sampling/корреляция; traffic management
- `[ObsEng]` гл. 16–18 — хранение, sampling, пайплайны
- `[Google]` гл. 20 — subsetting пулов
- `[OTel]` гл. 8 целиком — OTTL, стоимость телеметрии
