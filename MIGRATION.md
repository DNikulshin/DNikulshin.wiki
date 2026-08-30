# Migration Guide

## Проблема текущего состояния

Текущая Wiki содержит весь паттерн на странице `Home`. На странице уже виден большой автоматически сформированный список заголовков.

Для дальнейшего развития документации лучше сделать `Home` короткой entry point страницей и вынести материал в тематические pages.

## Целевое состояние

```text
Home
 ├─ Pattern Overview
 ├─ Architecture
 ├─ Monorepo Structure
 ├─ Service Internal Architecture
 ├─ Dependency Rules
 ├─ PNPM Workspaces
 ├─ Turborepo
 ├─ Contracts & Communication
 ├─ Runtime & Data Boundaries
 ├─ Evolution & Extraction
 ├─ Anti-Patterns
 ├─ Implementation Guide
 ├─ Architecture Checklist
 └─ Glossary
```

## Порядок миграции

1. Сделать backup текущей Wiki.
2. Склонировать Wiki repository локально.
3. Скопировать подготовленные `.md` файлы в корень Wiki.
4. Добавить `_Sidebar.md`.
5. Проверить ссылки.
6. Проверить Wiki в браузере.
7. Только после проверки заменить старый монолитный Home новой короткой страницей.

Старую версию рекомендуется временно сохранить как архив.
