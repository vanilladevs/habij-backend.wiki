

## Users
- uuid UUID
- full_name VARCHAR
- password_hash VARCHAR
- created_at DATETIME
- updated_at DATETIME
- deleted_at DATETIME

## Habits
- uuid UUID
- title VARCHAR
- type ENUM("BOOLEAN", "NUMERIC", "TIMER")
- goal ?
- user_id INTEGER -> Users.id
- created_at DATETIME
- updated_at DATETIME
- deleted_at DATETIME

## Records
- uuid UUID
- date DATE
- amount ?
- habit_id INTEGER -> Habits.id
- created_at DATETIME
- updated_at DATETIME
- deleted_at DATETIME
