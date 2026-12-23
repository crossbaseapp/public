# Crossbase

**One client for all your data sources in VS Code.**

Built for developers working across multiple data sources. Browse schemas, run SQL, view and edit data, and build charts without leaving your editor.

![Crossbase in VS Code](https://crossbase.app/og-image.png)

## Supported Data Sources

| Data Source | Supported Versions |
| --- | --- |
| PostgreSQL | `12–18.x` |
| MySQL | `5.7–9.x` |
| MariaDB | `10.6–12.x` |
| SQL Server | `2017–2025 & Azure SQL` |
| SQLite | `3.x` |
| ClickHouse | `24.8+ & Cloud` |

Supports encrypted SSL/TLS connections and cloud-hosted data sources such as AWS RDS, Azure SQL, ClickHouse Cloud, and more. Available SSL/TLS options vary by data source.

## Features

- **Instant Connection Setup**: Use **Connection Discovery** (`Discover Connections`) to statically scan your workspace for `.env` files, Docker Compose manifests, project configs (ASP.NET Core, Spring Boot, Prisma, Sequelize, Rails, Django, Supabase), and local SQLite files, or paste a connection string (`postgres://`, `mysql://`, `mariadb://`, `mssql://`, `jdbc:`, ADO.NET, libpq, `sqlite://`, `file:`, `clickhouse://`, `http(s)://`) via `Import Connection String` in the **Connection Editor**. Both auto-detect the data source, prefill fields, and let you verify with `Test Connection`; secrets are never logged or persisted until you click `Save`.
- **Connection Explorer & Connection Colors**: Organize connections in nested folders with drag-and-drop ordering. Assign **Connection Colors** to folders or individual connections; colors cascade across the **Connection Explorer** tree, the VS Code status bar item (icon and text), and the **Crossbase panel** top border.
- **Query Execution & Cancellation**: Bind any SQL file to a connection and database (and schema, where supported) with context persisted across VS Code restarts. Run queries with `Cmd+Enter` (`Ctrl+Enter` on Windows/Linux), track elapsed time in the status bar, and cancel long-running queries anytime. Results open automatically in the **Crossbase panel** at the bottom without stealing editor focus, with `RESULT` tabs and a `Messages` tab for execution statuses and timing.
- **Visual Data Grid & Inline Editing**: Search, sort, and paginate results directly in the grid, and open the side value preview to inspect formatted JSON and long text. Edit cells inline, set values to `NULL`, and add or delete rows with color-coded highlights (edited, added, deleted). Preview the generated SQL before applying or discarding pending updates.
- **Built-in Charts**: Switch any query result between `Table` and `Chart` modes in one click without exporting. Supports 10 chart types (Bar, Line, Area, Pie, Scatter, Heatmap, and more) with auto-selected axes, `X`/`Y`/`Dimension` column toggles, saved chart configurations, and `General` and `Advanced` settings that adapt to your VS Code theme.
- **Production-Safe by Design**: Enable **Read-Only Mode** for three layered safeguards: pre-flight SQL checks that block write queries before execution, disabled inline grid editing in the **Crossbase panel**, and server-side read-only session enforcement where supported.
- **Team-Friendly Storage & Local-First Privacy**: Manage connections across four scopes merged in `Local → Workspace → Folder → User` order. Commit non-secret `Workspace` and `Folder` configs to Git, keep `Local` overrides private, and sync `User (Global)` via VS Code Settings Sync. Crossbase connects directly from your machine to your data sources; passwords and tokens stay strictly in your OS keychain or in-memory `session` storage and are never sent to Crossbase servers.

## Getting Started

1. Install **Crossbase** from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=crossbase.crossbase).
2. Open the **Crossbase** icon in the VS Code Activity Bar.
3. Click `+` to create a connection or use `Import Connection String` in the **Connection Editor**, then verify with `Test Connection`.
4. Open a `.sql` file, select your connection and database, and press `Cmd+Enter` (`Ctrl+Enter` on Windows/Linux) to run a query.

## Environment Support

Crossbase is officially supported in standard desktop VS Code today. Official support for WSL, Dev Containers, Remote SSH, and VS Code forks is on the roadmap.

## Pricing & Licensing

During Preview, Crossbase is completely free with no restrictions. Under the Free Tier, Crossbase is free for:

- **Non-commercial use**: Personal projects, education, academic research, or open-source development.
- **Small commercial use**: Commercial work by an individual (sole proprietor or freelancer) or an organization/company with **both** up to 3 total personnel (including employees and contractors) **and** less than $200,000 USD in annual gross revenue and total funding raised (including affiliates and parent entities).

A commercial license is required for organizations exceeding either threshold. See the [License](https://crossbase.app/eula) for full terms.

## Links

- [Website](https://crossbase.app)
- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=crossbase.crossbase)
- [Report an Issue / Feedback](https://github.com/crossbaseapp/public/issues)
- [License](https://crossbase.app/eula)
