# Crossbase

**Database, SQL, NoSQL, and cache client for PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, ClickHouse, and Redis in VS Code.**

Built for developers working across relational databases, analytics engines, and caches. Browse schemas and Redis keys, run SQL queries and Redis commands with context-aware autocomplete, view and edit data inline, build charts, and monitor live server activity without leaving your editor.

![Crossbase VS Code database, SQL, and Redis client showing connection explorer, query results, and charts](https://crossbase.app/og-image.png)

## Supported Data Sources

| Data Source | Supported Versions |
| --- | --- |
| PostgreSQL (Postgres) | `12–18.x` |
| MySQL | `5.7–9.x` |
| MariaDB | `10.6–12.x` |
| SQL Server (MSSQL) | `2017–2025 & Azure SQL Database` |
| SQLite | `3.x` |
| ClickHouse | `24.8+ & Cloud` |
| Redis | `6.x–8.x (Standalone, Sentinel, Cluster)` |

Supports encrypted SSL/TLS connections and cloud-hosted services such as AWS RDS, Azure SQL, ClickHouse Cloud, Redis Cloud, and more. Available SSL/TLS options vary by data source.

## Features

### SQL & Redis Editor, Execution & Autocomplete

- **Context-Aware Autocomplete (IntelliSense)**: Dialect-aware code completion for MySQL, MariaDB, PostgreSQL, SQL Server, ClickHouse, and SQLite (keywords, databases, schemas, tables, views, columns, routines, table aliases, CTEs, and automatic identifier quoting), plus Redis command and key completion. Use `Crossbase: Refresh Completion Cache` to update cached metadata anytime.
- **Persistent Editor Context**: Bind any `.sql` or `.redis` file (with syntax highlighting for Redis) to a connection and database (and schema, where supported) with context persisted across VS Code restarts.
- **Fast Execution & Cancellation**: Run queries with `Cmd+Enter` (`Ctrl+Enter` on Windows/Linux), track elapsed time in the status bar, and cancel long-running queries anytime. Results open in the **Crossbase panel** without stealing editor focus, with `RESULT` tabs and a `Messages` tab for execution statuses and timing.

### Visual Data Grid & Inline Table Editor

- **Explore Query Results**: Search, sort, and paginate results directly in the grid, and open the side value preview to inspect formatted JSON and long text.
- **Safe Inline Editing**: Edit cells inline, set values to `NULL`, and add or delete rows with color-coded highlights (edited, added, deleted). Preview the generated SQL before applying or discarding pending updates.

### Built-in Charts & Data Visualization

- **One-Click Visualization**: Switch any query result between `Table` and `Chart` modes without exporting.
- **Flexible Configuration**: Supports 10 chart types (Bar, Line, Area, Pie, Scatter, Heatmap, and more) with auto-selected axes, `X`/`Y`/`Dimension` column toggles, saved chart configurations, and `General` and `Advanced` settings that adapt to your VS Code theme.

### Server Monitoring & Live Dashboards

- **Built-in Monitoring Views**: Inspect `Dashboard`, `Sessions`, `Server Status`, `Variables`, `Top Queries`, and `Replication` directly from the `Monitoring` folder in the **Connection Explorer** for **MySQL**, **MariaDB**, **PostgreSQL**, **SQL Server**, **ClickHouse**, and **Redis**.
- **Live Metrics & Auto-Refresh**: Track real-time activity with rolling metric charts and searchable, sortable tables. Refresh manually or set an `Auto-refresh` interval (`1s`–`1m`) that pauses automatically in background tabs.
- **Safe Session Management**: Cancel running queries or terminate active sessions directly from the `Sessions` view with confirmation prompts and automatic protection in **Read-Only Mode**.

### Instant Connection Setup & Auto-Discovery

- **Connection Discovery**: Run `Discover Connections` to statically scan your workspace for `.env` files, Docker Compose manifests, project configs (ASP.NET Core, Spring Boot, Prisma, Sequelize, Rails, Django, Supabase), and local SQLite files.
- **Import Connection String**: Paste a URI or key-value string (`postgres://`, `mysql://`, `mariadb://`, `mssql://`, `jdbc:`, ADO.NET, libpq, `sqlite://`, `file:`, `clickhouse://`, `http(s)://`, `redis://`, `rediss://`) in the **Connection Editor** to auto-detect the data source and prefill fields.
- **Environment Variable Substitution**: Use `${env:VAR}` placeholders in text, file, and textarea connection fields, resolved fresh from system environment variables, `.env.local`, and `.env` on connect and `Test Connection`.
- **Safe Verification**: Test connectivity with `Test Connection` before saving; secrets are never logged or persisted until you click `Save`.

### Connection Explorer, Filtering & Connection Colors

- **Schema, Object & Key Browser**: Organize connections in nested folders with drag-and-drop ordering. Browse databases, schemas, tables, views, routines, server-level objects (roles, users, logins, and triggers where supported), and Redis databases and key namespaces.
- **Lazy Loading & Object Filtering**: Load objects incrementally as you browse so data sources with many objects stay fast and responsive, and filter directly in the **Connection Explorer** to find objects quickly.
- **Connection Colors**: Assign colors to folders or individual connections; colors cascade across the **Connection Explorer** tree, the VS Code status bar item (icon and text), and the **Crossbase panel** top border.

### Production-Safe Read-Only Mode

- **Three Layered Safeguards**: Enable **Read-Only Mode** for pre-flight query and command checks that block write operations before execution, disabled inline grid editing in the **Crossbase panel**, and server-side read-only session enforcement where supported.

### Team-Friendly Storage & Local-First Privacy

- **Git-Friendly Scopes**: Manage connections across four scopes merged in `Local → Workspace → Folder → User` order. Commit non-secret `Workspace` and `Folder` configs to Git, keep `Local` overrides private, and sync `User (Global)` via VS Code Settings Sync.
- **Local-First Security**: Crossbase connects directly from your machine to your databases; passwords and tokens stay strictly in your OS keychain or in-memory `session` storage and are never sent to Crossbase servers.

## Getting Started

1. Install **Crossbase** from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=crossbase.crossbase) or [Open VSX Registry](https://open-vsx.org/extension/crossbase/crossbase).
2. Open the **Crossbase** icon in the VS Code Activity Bar.
3. Click `+` to create a connection, run `Discover Connections`, or use `Import Connection String` in the **Connection Editor**, then verify with `Test Connection`.
4. Open a `.sql` or `.redis` file, select your connection and database, and press `Cmd+Enter` (`Ctrl+Enter` on Windows/Linux) to run a query or command.

## Environment Support

Crossbase officially supports desktop VS Code as well as the following VS Code forks:

- **Antigravity**
- **Grok Build (Cursor)**
- **Devin Desktop (Windsurf)**
- **Kiro**

Crossbase is also published on [Open VSX](https://open-vsx.org/extension/crossbase/crossbase) for other VS Code-compatible editors. Official support for WSL, Dev Containers, and Remote SSH is on the roadmap.

## Pricing & Licensing

During Preview, Crossbase is completely free with no restrictions. Under the Free Tier, Crossbase is free for:

- **Non-commercial use**: Personal projects, education, academic research, or open-source development.
- **Small commercial use**: Commercial work by an individual (sole proprietor or freelancer) or an organization/company with **both** up to 3 total personnel (including employees and contractors) **and** less than $200,000 USD in annual gross revenue and total funding raised (including affiliates and parent entities).

A commercial license is required for organizations exceeding either threshold. See the [License](https://crossbase.app/eula) for full terms.

## Telemetry

Crossbase collects anonymous usage and error telemetry to help improve reliability and guide feature development.

- **What is collected**: High-level feature usage, data source types, counts, durations, safe error codes, and basic environment metadata (extension version, editor version, OS, and anonymous VS Code machine/session IDs).
- **What is never collected**: SQL or Redis queries, database/schema/table/column/key names, hostnames, ports, connection strings, credentials, file paths, query result values, or raw driver error messages.
- **How to disable or inspect**: Crossbase strictly respects VS Code's global `telemetry.telemetryLevel` setting (`all`, `error`, `crash`, `off`). Set `telemetry.telemetryLevel` to `off` in VS Code Settings to disable telemetry completely. You can also inspect events sent by Crossbase in VS Code's `Telemetry` output channel.

See the [Privacy Policy](https://crossbase.app/privacy) for full details.

## Links

- [Website](https://crossbase.app)
- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=crossbase.crossbase)
- [Open VSX Registry](https://open-vsx.org/extension/crossbase/crossbase)
- [Report an Issue / Feedback](https://github.com/crossbaseapp/public/issues)
- [License](https://crossbase.app/eula)
- [Privacy Policy](https://crossbase.app/privacy)
