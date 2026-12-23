# Changelog

All notable user-facing changes to Crossbase will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
