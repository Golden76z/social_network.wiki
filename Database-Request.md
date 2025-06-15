# Database Transactions, CRUD Functions, and Migrations Guide

## 1. Transactions

### What is a Transaction?

A **transaction** is a sequence of one or more SQL operations executed as a single unit. Transactions ensure that either all operations succeed (commit) or none are applied (rollback), maintaining data integrity.

### Why Use Transactions?

- **Atomicity**: All operations in a transaction succeed or none do.
- **Consistency**: The database remains in a valid state.
- **Isolation**: Transactions do not interfere with each other.
- **Durability**: Once committed, changes are permanent.

### How to Use Transactions in Go (with `database/sql`)

```go
tx, err := db.Begin()
if err != nil {
    // handle error
}
defer func() {
    if err != nil {
        tx.Rollback()
    } else {
        _ = tx.Commit()
    }
}()

_, err = tx.Exec("INSERT INTO users (name) VALUES (?)", "Alice")
// ... more queries ...
```

- Always use `defer` to ensure rollback on error.
- Call `tx.Commit()` only if all operations succeed.

---

## 2. CRUD Functions

### What is CRUD?

CRUD stands for **Create, Read, Update, Delete**—the four basic operations for persistent storage.

| Operation | SQL Example         | Go Example (with `database/sql`)         |
|-----------|---------------------|------------------------------------------|
| Create    | `INSERT INTO ...`   | `db.Exec("INSERT INTO ...")`             |
| Read      | `SELECT ...`        | `db.QueryRow("SELECT ...")`              |
| Update    | `UPDATE ...`        | `db.Exec("UPDATE ...")`                  |
| Delete    | `DELETE FROM ...`   | `db.Exec("DELETE FROM ...")`             |

### Example: User CRUD in Go

```go
// Create
func CreateUser(db *sql.DB, name string) error {
    _, err := db.Exec("INSERT INTO users (name) VALUES (?)", name)
    return err
}

// Read
func GetUserByID(db *sql.DB, id int64) (*User, error) {
    row := db.QueryRow("SELECT id, name FROM users WHERE id = ?", id)
    var user User
    err := row.Scan(&user.ID, &user.Name)
    return &user, err
}

// Update
func UpdateUserName(db *sql.DB, id int64, newName string) error {
    _, err := db.Exec("UPDATE users SET name = ? WHERE id = ?", newName, id)
    return err
}

// Delete
func DeleteUser(db *sql.DB, id int64) error {
    _, err := db.Exec("DELETE FROM users WHERE id = ?", id)
    return err
}
```

- Use transactions for multiple related operations.
- Always check for errors.

---

## 3. Migrations

### What is a Migration?

A **migration** is a script that modifies the database schema (structure), such as creating or altering tables.

### Why Use Migrations?

- To version and track changes to your database schema.
- To automate schema updates across environments (dev, test, prod).

### How to Use Migrations

1. **Write migration files** (usually `.sql` files) with `CREATE TABLE`, `ALTER TABLE`, etc.
2. **Apply migrations** in order, either manually or with a migration tool.

#### Example Migration File

```sql
-- 0001_create_users_table.up.sql
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(100) NOT NULL
);
```

#### Applying Migrations in Go

You can use tools like [golang-migrate](https://github.com/golang-migrate/migrate) or run SQL files manually:

```go
sqlBytes, _ := os.ReadFile("0001_create_users_table.up.sql")
_, err := db.Exec(string(sqlBytes))
```

- Always apply migrations in order.
- Keep migrations in versioned files for reproducibility.

---

## Summary

- **Transactions** ensure safe, atomic operations—use them for multi-step changes.
- **CRUD functions** are your basic building blocks for interacting with the database.
- **Migrations** manage your schema changes in a controlled, versioned way.

**Tip:** Always test your migrations and CRUD functions with unit tests to