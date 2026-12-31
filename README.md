# BizPulse

Сквозной учебный пет-проект: личный хаб для маленького селлера на маркетплейсах (аналитика продаж и остатков, юнит-экономика, мини-CRM, ИИ/RAG, уведомления и обмен данными).

- **Продовый поддомен:** `https://app.motomov.ru`
- **Стек:** Python 3.12 · FastAPI · pandas · PostgreSQL + pgvector · SQLAlchemy + Alembic · Docker Compose · Caddy · n8n · Telegram Bot API · pytest

## Дорожная карта
- [ ] **Этап 0:** VPS (Beget), DNS (`motomov.ru`), SSH, `ufw`, Docker, Caddy (авто-HTTPS), FastAPI `/health`
- [ ] **Этап 1:** Таблицы и отчёты (CSV/Excel → pandas → юнит-экономика и остатки)
- [ ] **Этап 2:** PostgreSQL + SQLAlchemy + Alembic (модели товаров, продаж, удержаний, остатков, CRM)
- [ ] **Этап 3:** Прод-гигиена (авторизация, бэкапы БД, логи, автодеплой через GitHub Actions)
- [ ] **Этап 4:** ИИ и RAG (`pgvector`, ответы на вопросы по данным и регламентам) + бонусный модуль ЕСКД
- [ ] **Этап 5:** Автоматизации (n8n, Telegram-бот, Google Sheets)
- [ ] **Этап 6:** Внешние интеграции (API маркетплейсов, Битрикс24, обмен с 1С JSON/XML)
- [ ] **Этап 7:** Тесты (`pytest`), финальный README, демо

## Быстрый старт (локально)
```bash
git clone https://github.com/AtomProj/bizpulse.git
cd bizpulse
cp .env.example .env
```

> ⚠️ **Правило безопасности:** секреты, пароли, API-ключи и приватные SSH-ключи хранятся **только** в `.env` локально и на сервере и никогда не попадают в репозиторий.
