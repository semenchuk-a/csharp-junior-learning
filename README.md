# C# Junior Learning

Репозиторий для подготовки к позиции Junior C# / ASP.NET Core разработчика.
Начало обучения 17.04.2026
Контакты: anton_semenchuk@rambler.ru \ Telegram @anton_semenchuk

## Структура

```
csharp-junior-learning/
├── LibraryLendingApi/              # Основной проект API (недели 3–7)
├── LibraryLendingApi.Tests/        # Unit-тесты (недели 5–6)
├── Week01-csharp-basics/           # Основы C# (неделя 1)
└── Week02-csharp-advanced/         # Углублённый C# (неделя 2)
```

**Примечание:** Недели 3–7 — работа ведётся в `LibraryLendingApi/`, папки не создаются.

## Запуск проекта

1. Открой `LibraryLendingApi/library-lending-api.csproj` в Visual Studio 2022
2. Запусти проект (F5)
3. Открой Swagger для тестирования API

## План обучения

- **Неделя 1**: Основы C# (типы, классы, интерфейсы, LINQ)
- **Неделя 2**: Углублённый C# (generics, records, async, JSON)
- **Неделя 3**: ASP.NET Core Minimal API
- **Неделя 4**: EF Core + PostgreSQL
- **Неделя 5**: Бизнес-логика и сервисы + Unit-тесты
- **Неделя 6**: DI, SOLID + Интеграционные тесты
- **Неделя 7**: Производительность (async, кэш, health checks)

## Мини-проект: Library Lending API

REST API для выдачи книг — развивается на протяжении всех недель:

- **Сущности**: `Book`, `Reader`, `Loan`
- **Функционал**: CRUD операции, выдача и возврат книг, проверка активных выдач
- **Стек**: .NET 10, ASP.NET Core, EF Core, PostgreSQL
