Nodra Desk supports two database engines:

- **SQLite:** Suitable for standalone applications, local development, and single-user installations.
- **PostgreSQL:** Suitable for multi-user ERP applications and shared deployments.

Database configuration is managed through `config.yaml`.

## 1. SQLite Configuration

SQLite is the default database.

Example:

```yaml
database:
  driver: sqlite
  dsn: ./data/nodra-desk.db
  max_open_connections: 1
  max_idle_connections: 1
  auto_migrate: true
```

Nodra Desk creates the database directory when necessary.

The database file will be:

```text
./data/nodra-desk.db
```

No separate database server or database creation command is required.

## 2. PostgreSQL Installation

Install PostgreSQL on your development or production server.

On Ubuntu or Debian:

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

Check the service:

```bash
sudo systemctl status postgresql
```

Open the PostgreSQL console:

```bash
sudo -u postgres psql
```

## 3. Create a PostgreSQL User

Inside the PostgreSQL console, create a dedicated database user.

```sql
CREATE USER myerp_user WITH PASSWORD 'your_secure_password';
```

Use a unique password and keep it private.

## 4. Create a Database

Create a database owned by the application user:

```sql
CREATE DATABASE myerp
OWNER myerp_user;
```

The application now has a dedicated database.

Exit PostgreSQL:

```sql
\q
```

## 5. Configure Nodra Desk

Open `config.yaml` and configure the PostgreSQL connection:

```yaml
app:
  name: my-erp
  environment: development
  data_dir: ./data

http:
  address: 127.0.0.1:8080

database:
  driver: postgres
  dsn: postgres://myerp_user:your_secure_password@localhost:5432/myerp?sslmode=disable
  max_open_connections: 10
  max_idle_connections: 5
  auto_migrate: true

storage:
  driver: local
  path: ./data/artifacts
```

Replace the username, password, host, port, and database name with your actual values.

`sslmode=disable` is intended for a local development connection. Use an appropriate TLS configuration for production deployments.

## 6. Environment Variable Configuration

Nodra Desk supports environment variables with the `NODRA_DESK_` prefix.

For example:

```bash
export NODRA_DESK_DATABASE_DRIVER=postgres
export NODRA_DESK_DATABASE_DSN='postgres://myerp_user:your_secure_password@localhost:5432/myerp?sslmode=disable'
```

You can also specify the configuration file:

```bash
export NODRA_DESK_CONFIG=config.yaml
```

Environment variables override the corresponding YAML configuration values.

Avoid placing database passwords in source control.

## 7. Database Connection Pool

The following settings control database connections:

```yaml
database:
  max_open_connections: 10
  max_idle_connections: 5
```

- `max_open_connections`: Maximum number of open database connections.
- `max_idle_connections`: Maximum number of idle connections retained in the pool.

Choose values according to database capacity and application workload.

## 8. Automatic Migration

The setting:

```yaml
database:
  auto_migrate: true
```

controls automatic creation of the framework's Ent-managed database schema during application startup.

For development, automatic migration is convenient.

For production, use reviewed, versioned migrations and disable automatic migration:

```yaml
database:
  auto_migrate: false
```

Application DocType schema synchronization is a separate migration concern and should be handled through the database migration workflow.

## 9. Start the Application

After configuring the database, start the application:

```bash
make dev
```

Or start the HTTP server:

```bash
make server
```

The application will attempt to connect using the configured database settings.

## 10. Common Connection Problems

### Connection refused

Check whether PostgreSQL is running:

```bash
sudo systemctl status postgresql
```

### Authentication failed

Check the database username and password.

### Database does not exist

Verify the database name:

```bash
sudo -u postgres psql -l
```

### Cannot connect remotely

Check PostgreSQL listening addresses, `pg_hba.conf`, firewall rules, and network access.

## Next Step

After configuring the database, continue to:

**Creating Your First ERP Application**

This guide explains how to start a new application using Nodra Desk, organize application modules, and prepare the project for business-specific DocTypes.