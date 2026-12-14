<h1><span>Installation and Development Setup</span></h1><p><span>This guide explains how to prepare a development environment for Nodra Desk and run the application for the first time.</span></p><h2><span>1. Prerequisites</span></h2><p><span>Install the following tools:</span></p>
Tool | Requirement
-- | --
Go | 1.26 or newer
Node.js | 20 or newer
pnpm | 12.10.1
Wails | v3.0.0
Git | Required

<p><span>The API health endpoint is:</span></p><pre><code><span>http://127.0.0.1:8080/healthz</span></code></pre><h2><span>8. Run Desktop Application</span></h2><p><span>Start the desktop application with frontend hot reload:</span></p><pre><code><span>make desktop-dev</span></code></pre><p><span>Build the desktop application:</span></p><pre><code><span>make desktop-build</span></code></pre><p><span>Launch the built desktop application:</span></p><pre><code><span>make desktop</span></code></pre><p><span>Desktop builds require the native dependencies for the target operating system.</span></p><h2><span>9. Run HTTP Server Separately</span></h2><p><span>Build and run the HTTP server:</span></p><pre><code><span>make server-build
make server</span></code></pre><p><span>The server reads its configuration from </span><code><span>config.yaml</span></code><span> by default.</span></p><p><span>You can specify another configuration file using:</span></p><pre><code><span>NODRA_DESK_CONFIG=path/to/config.yaml make server</span></code></pre><h2><span>10. Database Options</span></h2><p><span>Nodra Desk supports:</span></p><ul><li><p><span>SQLite for standalone applications and local development.</span></p></li><li><p><span>PostgreSQL for shared database deployments.</span></p></li></ul><p><span>Database configuration is managed through </span><code><span>config.yaml</span></code><span> and environment variables using the </span><code><span>NODRA_DESK_</span></code><span> prefix.</span></p><p><span>See the </span><strong><span>Database Configuration</span></strong><span> guide for instructions on creating and connecting a PostgreSQL database.</span></p><h2><span>Next Step</span></h2><p><span>After completing this guide, continue to:</span></p><p><strong><span>Database Configuration</span></strong></p><p><span>This guide will explain how to create a database, configure its connection, and prepare Nodra Desk for a new ERP application.</span></p># Installation and Development Setup

This guide explains how to prepare a development environment for Nodra Desk and run the application for the first time.

## 1. Prerequisites

Install the following tools:

| Tool | Requirement |
|---|---|
| Go | 1.26 or newer |
| Node.js | 20 or newer |
| pnpm | 12.10.1 |
| Wails | v3.0.0 |
| Git | Required |

For desktop development, install the native dependencies required by Wails v3 for your operating system.

For Linux, this includes the GTK and WebKitGTK development packages.

## 2. Clone the Repository

```bash
git clone https://github.com/subhasundardass/nodra-desk.git
cd nodra-desk
```

## 3. Install Wails CLI

```bash
go install github.com/wailsapp/wails/v3/cmd/wails3@v3.0.0
```

Make sure the Go binary directory is included in your system `PATH`.

Verify the installation:

```bash
wails3 version
```

## 4. Configure the Application

Create your local configuration file:

```bash
cp config.example.yaml config.yaml
```

The default configuration is:

```yaml
app:
  name: nodra-desk
  environment: development
  data_dir: ./data

http:
  address: 127.0.0.1:8080

database:
  driver: sqlite
  dsn: ./data/nodra-desk.db
  max_open_connections: 1
  max_idle_connections: 1
  auto_migrate: true

storage:
  driver: local
  path: ./data/artifacts
```

SQLite is the default database. The database and artifact directories are created as needed by the application.

Keep `config.yaml` local. Do not commit credentials or production configuration.

## 5. Install Frontend Dependencies

From the repository root:

```bash
make frontend-install
```

This installs the React and TypeScript frontend dependencies using pnpm.

## 6. Run Tests

Run the Go test suite:

```bash
make test
```

Run static analysis:

```bash
make vet
```

Build the frontend:

```bash
make frontend-build
```

## 7. Start Development Environment

To start the HTTP API and frontend together:

```bash
make dev
```

Development addresses:

| Service | Address |
|---|---|
| HTTP API | http://127.0.0.1:8080/ |
| Frontend | http://127.0.0.1:5173/ |

The API health endpoint is:

```text
http://127.0.0.1:8080/healthz
```

## 8. Run Desktop Application

Start the desktop application with frontend hot reload:

```bash
make desktop-dev
```

Build the desktop application:

```bash
make desktop-build
```

Launch the built desktop application:

```bash
make desktop
```

Desktop builds require the native dependencies for the target operating system.

## 9. Run HTTP Server Separately

Build and run the HTTP server:

```bash
make server-build
make server
```

The server reads its configuration from `config.yaml` by default.

You can specify another configuration file using:

```bash
NODRA_DESK_CONFIG=path/to/config.yaml make server
```

## 10. Database Options

Nodra Desk supports:

- SQLite for standalone applications and local development.
- PostgreSQL for shared database deployments.

Database configuration is managed through `config.yaml` and environment variables using the `NODRA_DESK_` prefix.

See the **Database Configuration** guide for instructions on creating and connecting a PostgreSQL database.

## Next Step

After completing this guide, continue to:

**Database Configuration**

This guide will explain how to create a database, configure its connection, and prepare Nodra Desk for a new ERP application.