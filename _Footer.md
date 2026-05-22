# Оглавление
## Схема базы данных
```sql
CREATE TABLE IF NOT EXISTS users (
    id    BIGSERIAL PRIMARY KEY,
    name  VARCHAR(100)  NOT NULL,
    login VARCHAR(16)   UNIQUE NOT NULL,
    email VARCHAR(16)   UNIQUE NOT NULL,
    password_hash  TEXT    NOT NULL,   -- SHA256-хэш пароля
)
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
```