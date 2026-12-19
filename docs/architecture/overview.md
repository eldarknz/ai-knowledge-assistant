# Обзор архитектуры

## Стиль

Modular Monolith (ADR-0001): одно backend-приложение с внутренними модулями и одно frontend-приложение. Микросервисов нет.

## Контекст

```text
Пользователь
 │
 ▼
Frontend (React + Vite + TypeScript)
 │  HTTP, SSE
 ▼
Backend (Go, modular monolith)
 │                 │
 ▼                 ▼
PostgreSQL    LLM-провайдеры
              (OpenAI API, Qwen4)
```

- Frontend работает только через API backend: прямых вызовов LLM из браузера нет.
- Backend изолирует бизнес-логику от LLM-провайдеров: логика работает через порты (интерфейсы), провайдеры — адаптеры (ADR-0002).
- PostgreSQL появляется на этапе, когда нужно хранение (см. [roadmap](../product/roadmap.md)).

## Документы

- [Требования к frontend](frontend.md)
- [Требования к backend](backend.md)
- [ADR](adr/) — архитектурные решения