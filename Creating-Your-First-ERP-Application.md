<p><span>This guide explains how to start a separate business application using Nodra Desk as its framework foundation.</span></p><p><span>Nodra Desk separates reusable framework capabilities from application-specific business logic. Your ERP application should keep its own modules, DocTypes, services, and frontend functionality separate from the universal platform.</span></p><blockquote><p><strong><span>Current implementation note:</span></strong><span> The framework is under active development. Some application-development workflows are not automated yet. This guide distinguishes implemented functionality from work that still needs to be added.</span></p></blockquote><h2><span>1. Create Your Application Repository</span></h2><p><span>Start by creating a separate repository from Nodra Desk.</span></p><p><span>You can fork the repository or create a new repository using its source code.</span></p><pre><code><span>git clone https://github.com/subhasundardass/nodra-desk.git my-erp
cd my-erp</span></code></pre><p><span>Initialize your own Git repository if you created a separate repository:</span></p><pre><code><span>git remote remove origin
git remote add origin https://github.com/YOUR-USERNAME/my-erp.git</span></code></pre><p><span>Replace the remote URL with your repository URL.</span></p><h2><span>2. Configure the Application</span></h2><p><span>Copy the example configuration:</span></p><pre><code><span>cp config.example.yaml config.yaml</span></code></pre><p><span>Edit </span><code><span>config.yaml</span></code><span>:</span></p><pre><code><span>app:
  name: my-erp
  environment: development
  data_dir: ./data

http:
  address: 127.0.0.1:8080

database:
  driver: sqlite
  dsn: ./data/my-erp.db
  max_open_connections: 1
  max_idle_connections: 1
  auto_migrate: true

storage:
  driver: local
  path: ./data/artifacts</span></code></pre><p><span>For PostgreSQL, configure the database driver and connection string instead.</span></p><p><span>See </span><a href="Database-Configuration"><span>Database Configuration</span></a><span> for database setup.</span></p><h2><span>3. Understand the Project Structure</span></h2><p><span>The important application directories are:</span></p><pre><code><span>my-erp/
├── cmd/
│   ├── desktop/
│   └── server/
│
├── doctypes/
│
├── ent/
│   └── schema/
│
├── frontend/
│   └── src/
│
├── internal/
│   ├── app/
│   ├── infrastructure/
│   ├── modules/
│   ├── platform/
│   └── transport/
│
├── migrations/
├── config.yaml
└── Makefile</span></code></pre><p><span>The main responsibilities are:</span></p>
Directory | Responsibility
-- | --
cmd/ | Desktop and server entry points
doctypes/ | Application DocType definitions
ent/schema/ | Ent database schemas
frontend/ | React application
internal/app/ | Application initialization and dependency wiring
internal/modules/ | Application-specific business modules
internal/platform/ | Reusable framework functionality
internal/infrastructure/ | Database and infrastructure adapters
internal/transport/ | Desktop and HTTP transports
migrations/ | Versioned database migrations

<p><span>Child and virtual DocTypes are excluded from normal resource registration.</span></p><p><span>The current metadata service contains an embedded </span><code><span>SalesInvoice</span></code><span> example and seeds it into the metadata repository.</span></p><p><span>The metadata API currently supports operations such as:</span></p><ul><li><p><span>Listing DocTypes</span></p></li><li><p><span>Retrieving DocType metadata</span></p></li><li><p><span>Validating DocType definitions</span></p></li><li><p><span>Generating a migration plan</span></p></li></ul><p><span>A complete filesystem-based metadata discovery and publication workflow is still required for general application development.</span></p><h2><span>7. Database and Ent</span></h2><p><span>Nodra Desk uses Ent ORM for its framework-managed database entities.</span></p><p><span>Ent schemas are maintained under:</span></p><pre><code><span>ent/schema/</span></code></pre><p><span>After changing an Ent schema, generate its code:</span></p><pre><code><span>go run entgo.io/ent/cmd/ent generate ./ent/schema</span></code></pre><p><span>For development, automatic Ent schema creation is controlled by:</span></p><pre><code><span>database:
  auto_migrate: true</span></code></pre><p><span>Production deployments should use reviewed, versioned migrations.</span></p><p><span>Remember that Ent code generation and application DocType metadata publication are separate responsibilities.</span></p><h2><span>8. Start Your Application</span></h2><p><span>Install frontend dependencies:</span></p><pre><code><span>make frontend-install</span></code></pre><p><span>Run the development environment:</span></p><pre><code><span>make dev</span></code></pre><p><span>Open the frontend:</span></p><pre><code><span>http://127.0.0.1:5173</span></code></pre><p><span>The HTTP API is available at:</span></p><pre><code><span>http://127.0.0.1:8080</span></code></pre><p><span>For desktop development:</span></p><pre><code><span>make desktop-dev</span></code></pre><p><span>For a server build:</span></p><pre><code><span>make server-build</span></code></pre><h2><span>9. Verify Your Application</span></h2><p><span>Run the project checks:</span></p><pre><code><span>make test
make vet
make frontend-build</span></code></pre><p><span>Build the desktop application:</span></p><pre><code><span>make desktop-build</span></code></pre><p><span>Build the HTTP server:</span></p><pre><code><span>make server-build</span></code></pre><h2><span>10. Recommended Application Development Order</span></h2><p><span>For a new ERP application, follow this order:</span></p><ol start="1"><li><p><span>Configure the application and database.</span></p></li><li><p><span>Identify the business modules.</span></p></li><li><p><span>Define the DocTypes and their relationships.</span></p></li><li><p><span>Define naming rules and document workflows.</span></p></li><li><p><span>Define role permissions.</span></p></li><li><p><span>Implement module services and business rules.</span></p></li><li><p><span>Register application resources and methods.</span></p></li><li><p><span>Build frontend forms, lists, and reports.</span></p></li><li><p><span>Test document operations and permissions.</span></p></li><li><p><span>Prepare versioned database migrations.</span></p></li></ol><h2><span>Current Development Limitations</span></h2><p><span>The following capabilities need further implementation before Nodra Desk offers a fully automated application-creation workflow:</span></p><ul><li><p><span>Automatic discovery of application modules.</span></p></li><li><p><span>Automatic discovery and publication of DocType JSON files.</span></p></li><li><p><span>A complete metadata publication workflow.</span></p></li><li><p><span>A CLI workflow for validating and managing application DocTypes.</span></p></li><li><p><span>Automated synchronization of application DocType schemas.</span></p></li><li><p><span>A standard application scaffolding command.</span></p></li></ul><p><span>The existing </span><code><span>nodra generate</span></code><span> command is currently only a command group; it does not yet generate a complete application or DocType.</span></p><h2><span>Next Step</span></h2><p><span>After understanding the application structure, continue with:</span></p><p><strong><span>DocType Definition and Field Types</span></strong></p><p><span>This will explain how to design DocTypes, choose field types, define relationships, and configure document workflows.</span></p># Creating Your First ERP Application

This guide explains how to start a separate business application using Nodra Desk as its framework foundation.

Nodra Desk separates reusable framework capabilities from application-specific business logic. Your ERP application should keep its own modules, DocTypes, services, and frontend functionality separate from the universal platform.

> **Current implementation note:** The framework is under active development. Some application-development workflows are not automated yet. This guide distinguishes implemented functionality from work that still needs to be added.

## 1. Create Your Application Repository

Start by creating a separate repository from Nodra Desk.

You can fork the repository or create a new repository using its source code.

```sh
git clone https://github.com/subhasundardass/nodra-desk.git my-erp
cd my-erp
```

Initialize your own Git repository if you created a separate repository:

```sh
git remote remove origin
git remote add origin https://github.com/YOUR-USERNAME/my-erp.git
```

Replace the remote URL with your repository URL.

## 2. Configure the Application

Copy the example configuration:

```sh
cp config.example.yaml config.yaml
```

Edit `config.yaml`:

```yaml
app:
  name: my-erp
  environment: development
  data_dir: ./data

http:
  address: 127.0.0.1:8080

database:
  driver: sqlite
  dsn: ./data/my-erp.db
  max_open_connections: 1
  max_idle_connections: 1
  auto_migrate: true

storage:
  driver: local
  path: ./data/artifacts
```

For PostgreSQL, configure the database driver and connection string instead.

See [[Database Configuration](https://github.com/subhasundardass/nodra-desk/wiki/Database-Configuration)](Database-Configuration) for database setup.

## 3. Understand the Project Structure

The important application directories are:

```text
my-erp/
├── cmd/
│   ├── desktop/
│   └── server/
│
├── doctypes/
│
├── ent/
│   └── schema/
│
├── frontend/
│   └── src/
│
├── internal/
│   ├── app/
│   ├── infrastructure/
│   ├── modules/
│   ├── platform/
│   └── transport/
│
├── migrations/
├── config.yaml
└── Makefile
```

The main responsibilities are:

| Directory | Responsibility |
|---|---|
| `cmd/` | Desktop and server entry points |
| `doctypes/` | Application DocType definitions |
| `ent/schema/` | Ent database schemas |
| `frontend/` | React application |
| `internal/app/` | Application initialization and dependency wiring |
| `internal/modules/` | Application-specific business modules |
| `internal/platform/` | Reusable framework functionality |
| `internal/infrastructure/` | Database and infrastructure adapters |
| `internal/transport/` | Desktop and HTTP transports |
| `migrations/` | Versioned database migrations |

## 4. Create an Application Module

Application-specific business logic belongs under:

```text
internal/modules/
```

For example, a sales application could use:

```text
internal/modules/
└── sales/
    ├── service.go
    ├── repository.go
    └── dto.go
```

A module should own its business rules and services.

Examples of possible modules:

- Sales
- Purchase
- Inventory
- Accounting
- Human Resources
- Manufacturing

Do not put application-specific business rules inside `internal/platform/`.

The platform should contain reusable framework capabilities, not the business logic of a particular ERP.

### Register the module

The current application initialization wires application services in:

```text
internal/app/services.go
```

The existing Jobs module is an example of this approach.

When adding a module:

1. Create its service and repository.
2. Provide the required infrastructure dependencies.
3. Initialize the service in the application wiring.
4. Register its operations with the appropriate runtime or transport.
5. Keep transport handlers thin.

Module registration is currently explicit; there is no automatic module discovery mechanism.

## 5. Define Your DocTypes

DocTypes describe the structure and behaviour of business resources.

A DocType definition can include:

- Name and module
- Fields and field types
- Naming rules
- Search fields
- Document workflow
- Role permissions

For example, a simple Customer DocType could be represented as:

```json
{
  "name": "Customer",
  "module": "Sales",
  "description": "Customer master",
  "naming_rule": "series",
  "naming_series": "CUS-#####",
  "fields": [
    {
      "fieldname": "customer_name",
      "label": "Customer Name",
      "fieldtype": "Data",
      "reqd": true,
      "in_list_view": true
    },
    {
      "fieldname": "email",
      "label": "Email",
      "fieldtype": "Data"
    },
    {
      "fieldname": "phone",
      "label": "Phone",
      "fieldtype": "Data"
    }
  ],
  "search_fields": [
    "customer_name",
    "email"
  ]
}
```

A suitable source location would be:

```text
doctypes/
└── sales/
    └── Customer/
        └── doctype.json
```

This illustrates the metadata format and a proposed application definition.

**Important:** The current runtime does not automatically scan this directory, publish new definitions, or synchronize arbitrary JSON files. Adding this file alone will not create a working Customer resource.

## 6. Understand Metadata and Runtime Registration

The runtime initializes published DocTypes and registers eligible resources and their standard operations.

The standard document operations include:

| Operation | Purpose |
|---|---|
| `get` | Retrieve a document |
| `create` | Create a document |
| `update` | Update a document |
| `delete` | Delete a document |
| `submit` | Submit a document |
| `cancel` | Cancel a document |

Child and virtual DocTypes are excluded from normal resource registration.

The current metadata service contains an embedded `SalesInvoice` example and seeds it into the metadata repository.

The metadata API currently supports operations such as:

- Listing DocTypes
- Retrieving DocType metadata
- Validating DocType definitions
- Generating a migration plan

A complete filesystem-based metadata discovery and publication workflow is still required for general application development.

## 7. Database and Ent

Nodra Desk uses Ent ORM for its framework-managed database entities.

Ent schemas are maintained under:

```text
ent/schema/
```

After changing an Ent schema, generate its code:

```sh
go run entgo.io/ent/cmd/ent generate ./ent/schema
```

For development, automatic Ent schema creation is controlled by:

```yaml
database:
  auto_migrate: true
```

Production deployments should use reviewed, versioned migrations.

Remember that Ent code generation and application DocType metadata publication are separate responsibilities.

## 8. Start Your Application

Install frontend dependencies:

```sh
make frontend-install
```

Run the development environment:

```sh
make dev
```

Open the frontend:

```text
http://127.0.0.1:5173
```

The HTTP API is available at:

```text
http://127.0.0.1:8080
```

For desktop development:

```sh
make desktop-dev
```

For a server build:

```sh
make server-build
```

## 9. Verify Your Application

Run the project checks:

```sh
make test
make vet
make frontend-build
```

Build the desktop application:

```sh
make desktop-build
```

Build the HTTP server:

```sh
make server-build
```

## 10. Recommended Application Development Order

For a new ERP application, follow this order:

1. Configure the application and database.
2. Identify the business modules.
3. Define the DocTypes and their relationships.
4. Define naming rules and document workflows.
5. Define role permissions.
6. Implement module services and business rules.
7. Register application resources and methods.
8. Build frontend forms, lists, and reports.
9. Test document operations and permissions.
10. Prepare versioned database migrations.

## Current Development Limitations

The following capabilities need further implementation before Nodra Desk offers a fully automated application-creation workflow:

- Automatic discovery of application modules.
- Automatic discovery and publication of DocType JSON files.
- A complete metadata publication workflow.
- A CLI workflow for validating and managing application DocTypes.
- Automated synchronization of application DocType schemas.
- A standard application scaffolding command.

The existing `nodra generate` command is currently only a command group; it does not yet generate a complete application or DocType.

## Next Step

After understanding the application structure, continue with:

**DocType Definition and Field Types**

This will explain how to design DocTypes, choose field types, define relationships, and configure document workflows.