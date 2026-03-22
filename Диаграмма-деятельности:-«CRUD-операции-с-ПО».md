@startuml
start
:Пользователь выбирает пункт "Добавить ПО";
:Система отображает форму ввода;

repeat
  :Пользователь вводит название ПО;
  :Пользователь вводит компанию-производителя;
  :Пользователь вводит год выпуска;
  :Пользователь вводит версию;
  :Пользователь вводит период поддержки;
  :Пользователь вводит цену;
  :Система проверяет корректность данных;
  
  if (Данные корректны?) then (да)
    :Система сохраняет запись в БД;
    :Система выводит ID новой записи;
    break
  else (нет)
    :Система отображает ошибку;
    :Система предлагает исправить данные;
  endif
repeat while (Пользователь не отменил ввод)

:Система обновляет отображение списка ПО;
stop
@enduml


---

### 2. `Тюшко-Вадим-Диаграммы-классов`

**Содержимое**:

```markdown
# Диаграммы классов

## 1. Диаграмма классов: Модель аутентификации

### Описание
Классы для управления аутентификацией пользователей.

### PlantUML

```plantuml
@startuml
class User {
  -id: int
  -username: string
  -passwordHash: string
  -role: string
  -lastLogin: datetime
  +authenticate(username, password): bool
  +changePassword(oldPwd, newPwd): bool
  +getRole(): string
}

class Session {
  -token: string
  -userId: int
  -createdAt: datetime
  -expiresAt: datetime
  +validate(): bool
  +destroy(): void
}

class AuthManager {
  -maxAttempts: int
  -lockoutDuration: int
  +login(username, password): Session
  +logout(token): void
  +checkAccess(token, permission): bool
}

User "1" -- "0..*" Session : creates
AuthManager --> User : manages
AuthManager --> Session : creates
@enduml