# Changelog

All notable user-facing changes to Crossbase will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.6.0 - 2027-01-01

### Added

- **Value Inspector: Formats & Toolbar**: Added a format selector (`Text`, `JSON`, `XML`, `HTML`, `YAML`, `SQL`) with automatic detection, syntax highlighting, and toolbar actions (`Format`, `Minify`, `Word Wrap`, `Find`, `Copy`) in the Data Viewer **Value Inspector**.
- **SQL Formatter**: Added built-in SQL formatting for VS Code (`Format Document`, `Format Selection`, `Format on Save`, and `editor.defaultFormatter`) with automatic dialect detection from the active **Document Connection Binding** (**MySQL**, **MariaDB**, **PostgreSQL**, **SQL Server**, **SQLite**, and **ClickHouse**), native VS Code indentation (`tabSize` / `insertSpaces`), and configurable style settings under `crossbase.sql.format.*`.
- **Telemetry**: Added anonymous usage and error telemetry that strictly respects VS Code's global `telemetry.telemetryLevel` setting (`all`, `error`, `crash`, `off`), runs only in production builds, and never collects queries, object or key names, hostnames, credentials, file paths, or table data.

### Fixed

- **Data Viewer: Uniform Row Height**: Fixed multiline text values expanding row heights in the Data Viewer table; all rows now maintain a uniform single-line height while browsing and inline editing without altering the underlying values.

## 0.5.0 - 2026-12-29

### Added

- **Redis Support**: Added built-in support for **Redis** connections.
- **Connection Explorer: Lazy Loading**: Load objects incrementally as you browse so data sources with a large number of objects stay fast and responsive.
- **Connection Explorer: Object Filtering**: Added filtering in the Connection Explorer to quickly find objects.

### Fixed

- **View Data Results**: Fixed an issue where the `Result` view was not always displayed when using `View Data`.

## 0.4.0 - 2026-12-26

### Added

- **Server Monitoring**: Added built-in monitoring views under the `Monitoring` folder in the Connection Explorer for **MySQL**, **MariaDB**, **PostgreSQL**, **SQL Server**, and **ClickHouse** (`Dashboard`, `Sessions`, `Server Status`, `Variables`, `Top Queries`, and `Replication`), featuring live metric charts, searchable and sortable tables, configurable `Auto-refresh` (pausing automatically in background tabs), and interactive session/query cancellation actions (disabled in `Read-Only` mode).

### Fixed

- **Chart View with Duplicate Column Names**: Fixed the Chart view rendering blank when query results contain duplicate column names (for example, `SELECT t.*, t.col FROM ...` or joins with overlapping column names).

## 0.3.0 - 2026-12-24

### Added

- **Connection Editor: Environment variable substitution**: Added `${env:VAR}` placeholder support for text, file, and textarea connection fields, resolved fresh on connect and `Test Connection` from system environment variables, `.env.local`, and `.env` without modifying Git-shared workspace settings.
- **Connection Explorer: Server-Level Objects**: Added server-level object folders alongside `Databases` with icons, metadata tooltips, and `Copy Name` support—`Roles` for PostgreSQL, `Users` for MySQL, `Users` and `Roles` for MariaDB and ClickHouse, and `Logins`, `Roles`, and `Triggers` for SQL Server (hidden on Azure SQL Database).
- **SQL Code Completion**: Added context-aware SQL autocompletion for **MySQL**, **MariaDB**, **PostgreSQL**, **ClickHouse**, and **SQLite** with dialect keywords, database objects (databases, schemas, tables, views, columns, and routines), table aliases, CTEs, and automatic identifier quoting based on the active connection and context, plus `Crossbase: Refresh Completion Cache` to update cached metadata.

### Fixed

- **Default Storage Scope for Root Connections and Groups**: Fixed `Save To` defaulting to `Local` instead of `Workspace` when creating new connections or connection groups at the root (`/`) in single-folder and multi-root workspaces (`User (Global)` continues to be used when no workspace is open).

## 0.2.0 - 2026-12-23

### Added

- **Connection Discovery**: Added `Discover Connections` to scan open workspace folders (`.env` files, Docker Compose, popular framework configs, and local SQLite databases) and prefill the Connection Editor from a QuickPick list.
- **Connection Explorer Empty State**: Added a welcome placeholder with a `New Connection` button when no connections or groups are configured.
- **Connection Group Storage Scope Editing**: Allowed changing a connection group's `Save To` storage scope (`Local`, `Workspace`, `Folder`, or `User (Global)`) directly in the Connection Group Editor without moving child groups or connections, with dynamic multi-scope and precedence warnings.

## 0.1.0 - 2026-12-22

### Added

- **Data Sources**: Built-in support for **PostgreSQL** (`12–18.x`), **MySQL** (`5.7–9.x`), **MariaDB** (`10.6–12.x`), **SQL Server** (`2017–2025 & Azure SQL`), **SQLite** (`3.x`, file and in-memory), and **ClickHouse** (`24.8+ & Cloud`), including SSL/TLS connections, schema browsing, SQL execution, and inline table editing (read-only results for ClickHouse).
- **Connection Explorer**: Organize connections in nested folders with drag-and-drop ordering, browse database objects on demand, and run quick actions (`Select Top 100`, `New Query`, `Copy Name`).
- **Connection Editor & String Import**: Configure and verify connections with `Test Connection`, or paste a connection string (URI, JDBC, ADO.NET, key-value, `file:`, or `http(s)://`) to auto-detect the data source and prefill fields.
- **Connection Colors**: Color-code folders and individual connections with cascading colors across the Connection Explorer, VS Code status bar, and Crossbase panel top border.
- **Read-Only Mode**: Protect production connections by blocking write queries before execution, disabling inline grid editing, and enforcing read-only database sessions where supported.
- **Query Execution & Cancellation**: Attach any SQL file to a connection and database (and schema, where supported) across restarts, run queries with `Cmd+Enter`, review statuses and timing in the `Messages` tab, and cancel long-running queries anytime from the editor, panel, or status bar timer.
- **Visual Data Grid & Editing**: Search, sort, and paginate query results in the Crossbase panel, inspect formatted JSON and long text in the value preview panel, edit cells or add and delete rows inline with color-coded highlights, and preview generated SQL before applying changes.
- **Built-in Charts**: Switch query results between `Table` and `Chart` views across 10 chart types with auto-selected axes, saved chart settings, and automatic VS Code theme adaptation.
- **Flexible Connection Storage**: Store connections across `Local`, `Workspace`, `Folder`, and `User` scopes for Git-friendly team sharing, while keeping passwords and tokens in your OS keychain or in-memory session storage.
- **Workspace Trust**: Accesses workspace connections and local database files only in trusted VS Code workspaces.
