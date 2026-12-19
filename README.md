# AI Knowledge Assistant

Учебный проект для освоения AI Product Engineering и прикладной разработки LLM-приложений. Проект последовательно развивается от простого LLM Playground до полноценного AI-ассистента с RAG, Evals, Agents, Workflows и механизмами безопасности.

## Стек

- **Frontend:** React, Vite, TypeScript
- **Backend:** Go
- **Database:** PostgreSQL
- **LLM:** OpenAI API, корпоративная модель Qwen4
- **Streaming:** Server-Sent Events (SSE)
- **Infrastructure:** Docker Compose
- **Architecture:** Modular Monolith

## Документация

- [Видение продукта](docs/product/vision.md) · [Roadmap](docs/product/roadmap.md)
- [Архитектура](docs/architecture/overview.md) · [ADR](docs/architecture/adr/)
- [Lifecycle изменений](docs/technical/change-lifecycle.md)
- [AGENTS.md](AGENTS.md) — правила для AI-агентов

Разработка идёт через [OpenSpec](openspec/): текущие требования — в `openspec/specs/`, предложения изменений — в `openspec/changes/`.

## Статус

**Этап 0 — foundation.** Настроены структура репозитория, документация и OpenSpec. Бизнес-логика и LLM-интеграция не реализованы.