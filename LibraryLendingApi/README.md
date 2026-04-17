# Library Lending API

REST API для выдачи книг. Сквозной проект этапа 1 (недели 1–7).

## Стек

- .NET 10
- ASP.NET Core Minimal API
- EF Core + Npgsql
- PostgreSQL
- xUnit + Moq (тесты)

## Быстрый старт

### 1. Установить PostgreSQL

**Вариант A: Docker (рекомендуется)**
```bash
docker run --name library-postgres -e POSTGRES_PASSWORD=devpass -p 5432:5432 -d postgres:16
```

**Вариант B: Локальная установка**
Скачай с [postgresql.org](https://www.postgresql.org/download/windows/)

### 2. Настроить строку подключения

Открой `appsettings.Development.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=library_db;Username=postgres;Password=devpass"
  }
}
```

**Для Production:** используй User Secrets или переменные окружения.

### 3. Запустить миграции
```bash
cd LibraryLendingApi
dotnet ef database update
```

### 4. Запустить проект
```bash
dotnet run
```

API доступно по адресу: `https://localhost:5001` (или порт из лога при запуске).

> **Примечание:** Порт запуска может отличаться — проверь `Properties/launchSettings.json`.

## Swagger

При запуске открой: `https://localhost:5001/swagger`

## Структура проекта

```
LibraryLendingApi/
├── Program.cs              # Minimal API endpoints, DI registration
├── Models/                 # Domain entities (Book, Reader, Loan)
├── Data/                   # DbContext, migrations
├── Services/               # Business logic
├── appsettings.json        # Common configuration
└── appsettings.Development.json  # Development-specific config
```

## Основные эндпоинты

| Метод | Путь | Описание |
|-------|------|----------|
| GET | /api/books | Список всех книг |
| GET | /api/books/{id} | Книга по ID |
| POST | /api/books | Создать книгу |
| GET | /api/readers | Список читателей |
| POST | /api/loans | Выдать книгу |
| PUT | /api/loans/{id}/return | Вернуть книгу |

## Команды EF Core

```bash
# Создать миграцию
dotnet ef migrations add <имя_миграции>

# Применить миграции
dotnet ef database update

# Удалить последнюю миграцию
dotnet ef migrations remove
```

## Тесты

Создай проект тестов:
```bash
dotnet new xunit -n LibraryLendingApi.Tests
```

Установи пакеты:
```bash
cd LibraryLendingApi.Tests
dotnet add reference ../LibraryLendingApi.csproj
dotnet add package Moq
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

Запуск тестов:
```bash
dotnet test
```

**Покрытие:**
- Unit-тесты для `LoanService` (выдача, возврат книг)
- Интеграционные тесты для API endpoints

## Чек-лист завершения этапа

- [ ] Неделя 3: Minimal API работает
- [ ] Неделя 4: EF Core + PostgreSQL подключены
- [ ] Неделя 5: Бизнес-логика (выдача/возврат книг)
- [ ] Неделя 6: DI и интерфейсы настроены
- [ ] Неделя 7: Health checks + кэш + релиз v0.1
