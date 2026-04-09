# S3 Frontend для MinIO — Сравнительный обзор

Исследование web-интерфейсов для навигации по S3-совместимому хранилищу (MinIO).

## Контекст

Централизованное хранилище ~100 TB на базе MinIO для архивных ассетов из SVN, Perforce, Stash, GitLab/GitHub, file shares.

## Что внутри

Сравнение 7 решений:

**Open-source (5):**
- Filestash
- Pydio Cells
- Nextcloud + External Storage
- S3 Manager (Cloudlena)
- OpenMaxIO Console

**Коммерческие (2):**
- MinIO AIStor Console
- Cloudian HyperStore + CMC

Для каждого — плюсы/минусы, сводная таблица по критериям: SSO, RBAC, превью, деплой, стоимость.

## Деплой

Статический HTML — открывается в браузере или деплоится на Vercel / GitHub Pages.

```bash
# Vercel CLI
vercel

# Или просто открыть
open index.html
```

## Дата исследования

Апрель 2026
