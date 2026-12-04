[![Devart MCP Server for QuickBooks Online](https://github.com/devart-ai-connectivity/.github/blob/main/assets/cover-banner-mcp-server-for-quickbooks-online.webp?raw=true)](https://www.devart.com/mcp/quickbooks/?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks)

[![NuGet](https://img.shields.io/nuget/v/Devart.Mcp.QuickBooks?label=NuGet)](https://www.nuget.org/packages/Devart.Mcp.QuickBooks) [![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.devart%2Fmcp--quickbooks-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.devart/mcp-quickbooks)

### Version 1.1.0

**[What's new](https://github.com/devart-ai-connectivity/devart-mcp-server-quickbooks-online/releases/latest)** · [Changelog](CHANGELOG.md)

# Devart MCP Server for QuickBooks Online

Devart MCP Server for QuickBooks Online is a self-hosted Model Context Protocol (MCP) server that gives AI clients structured access to your QuickBooks Online data—schema, queries, and writes. It runs in your environment on Windows and is free to use.

The server comes in two editions built from this repository:

| Edition | How you get it | Connects through |
|---|---|---|
| **ADO.NET** | NuGet .NET tool [`Devart.Mcp.QuickBooks`](https://www.nuget.org/packages/Devart.Mcp.QuickBooks), MCP Registry name `com.devart/mcp-quickbooks` | Devart dotConnect for QuickBooks Online, included in the package |
| **ODBC** | Windows installer from [devart.com](https://www.devart.com/mcp/quickbooks/download.html?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks) | Devart ODBC Driver for QuickBooks Online, installed with the server |

## Key benefits

Devart MCP Server for QuickBooks Online allows you to:

* Work with data intuitively through natural language.
* Retrieve the required data for analysis within minutes.
* Report on your data faster with AI-powered assistance.
* Minimize manual data handling and integration maintenance.

## How it works

The server exposes your QuickBooks Online data model—objects and fields, presented as tables and columns—to the AI client as MCP tools. The AI client uses this schema to compose SQL queries and sends them to the server as tool calls. The server runs the queries through dotConnect for QuickBooks Online or Devart ODBC Driver for QuickBooks Online, which call the QuickBooks Online API, and returns structured results. Nothing is routed through a Devart-hosted service.

![Devart MCP Server architecture](https://github.com/devart-ai-connectivity/.github/blob/main/assets/how_mcp_works_single.webp?raw=true)

## Available tools

The server exposes 11 tools. Tool names are prefixed with the connection profile name, for example `my_quickbooks_get_tables`.

| Category | Tools |
|---|---|
| Schema | `get_tables`, `get_columns`, `get_primary_keys`, `get_foreign_keys`, `get_indexes` |
| Read | `execute_reader`, `count_rows` |
| Write | `execute_nonquery`, `add_row` |
| Server | `instructions`, `config` |

The server includes write tools: `execute_nonquery` runs INSERT, UPDATE, and DELETE statements, and `add_row` inserts records. For read-only access, see [Security and access control](#security-and-access-control).

## Transports

| Transport | How it works |
|---|---|
| stdio | The AI client starts the server as a local process. Use it when the AI client runs on the same computer. |
| HTTP | You start the server, and AI clients connect to `http://localhost:8080` (Streamable HTTP) or `http://localhost:8080/sse` (SSE). The HTTP transport doesn't use authentication, so keep the server bound to `localhost`. |

## Quick start

### Option 1: NuGet package (ADO.NET)

**Prerequisites**

* Windows x64.
* .NET 8 or later, including the ASP.NET Core shared framework. `dnx` requires .NET 10 or later. For .NET 8 and .NET 9, see the [package README](https://www.nuget.org/packages/Devart.Mcp.QuickBooks#readme-body-tab).
* A dotConnect for QuickBooks Online license key. On the [licensing page](https://secure.devart.com/licenses?product=dotconnect/quickbooks&source=activation), sign in to copy your key or register for a free 30-day trial.

**Step 1: Create a connection profile**

```
dnx Devart.Mcp.QuickBooks@1.1.0 config add my_quickbooks --connection-string "Authentication Type=OAuthInteractive;Sandbox=False;License Key=your_license_key;" --protocol-type stdio
```

`Authentication Type=OAuthInteractive` signs you in to QuickBooks Online interactively. To connect to a sandbox company, set `Sandbox=True`. For all connection string parameters, see the [dotConnect for QuickBooks Online connection string reference](https://www.devart.com/dotconnect/quickbooks/connection-strings.html?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks).

**Step 2: Add the server to your AI client**

In Visual Studio Code, run **MCP: Open User Configuration** from the Command Palette and add:

```json
{
  "servers": {
    "devart-quickbooks": {
      "type": "stdio",
      "command": "dnx",
      "args": ["Devart.Mcp.QuickBooks@1.1.0", "run", "my_quickbooks"]
    }
  }
}
```

The AI client starts the server automatically. Instead of a profile, you can pass the connection string in the `DEVART_MCP_QUICKBOOKS_CONNECTION` environment variable.

Configuration examples for Visual Studio, Claude Desktop, Cline, Codex, Cursor, Windsurf, and Zed, the .NET 8 and .NET 9 setup, and the HTTP transport setup are in the [package README on NuGet](https://www.nuget.org/packages/Devart.Mcp.QuickBooks#readme-body-tab).

### Option 2: Windows installer (ODBC)

1\. [Download](https://www.devart.com/mcp/quickbooks/download.html?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks) and [install](https://docs.devart.com/mcp/installation.html) Devart MCP Server for QuickBooks Online. The installer also installs Devart ODBC Driver for QuickBooks Online and .NET 8.

2\. In Devart MCP Server for QuickBooks Online, [configure your data connection, transport, and integration settings](https://docs.devart.com/mcp/connection-configuration.html). For all connection string parameters, see the [Devart ODBC Driver for QuickBooks Online connection string reference](https://docs.devart.com/odbc/quickbooks/connection_options.htm).

![Devart MCP Server configuration](https://github.com/devart-ai-connectivity/.github/blob/main/assets/mcp-servers-gui.webp?raw=true)

3\. Run your first natural-language query.

[![Need an MCP Server for multiple data sources?](https://github.com/devart-ai-connectivity/.github/blob/main/assets/need-mcp-server-universal.webp?raw=true)](https://www.devart.com/mcp/universal/?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks)

## Security and access control

The server includes write tools and can do anything the account in the connection string is allowed to do. To limit an AI client to reading data:

| Edition | Read-only access |
|---|---|
| ADO.NET (NuGet) | Add `Readonly=true` to the connection string |
| ODBC (installer) | — |

To limit what an AI client can read, give the account access only to the data it needs.

* **Self-hosted.** The server runs on your computer, not on Devart infrastructure, and connects to QuickBooks Online from there. Query results go to your AI client and its AI model provider.
* **Network access.** The HTTP transport doesn't use authentication. Keep the server bound to `localhost`, the default address. See [Transports](#transports).

## Manual installation and configuration 

**Prerequisites** 

Before building and running Devart MCP Server for QuickBooks Online, ensure the following components are installed:

* [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
* **ADO.NET connection** — **Devart.AI.McpServer.AdoNet.QuickBooks.csproj** Devart dotConnect for QuickBooks Online (installed automatically via NuGet during build)
* **ODBC connection** — **Devart.AI.McpServer.Odbc.QuickBooks.csproj** [Devart ODBC Driver for QuickBooks Online](https://www.devart.com/odbc/quickbooks/download.html) (requires manual download and installation)

**Step 1: Clone the repository**

Clone the project repository and navigate to the project directory:

1\. Open **Command Prompt**.

2\. Enter the following command:

```cmd
git clone https://github.com/devart-ai-connectivity/devart-mcp-server-quickbooks-online.git
cd devart-mcp-server-quickbooks-online
```

**Step 2: Build the MCP Server from source**

You can build Devart MCP Server for QuickBooks Online from source using either of the supported database connectivity technologies: ADO.NET or ODBC.

* To build the MCP server with ADO.NET, run the following command:

```cmd
dotnet publish Devart.AI.McpServer.AdoNet/Devart.AI.McpServer.AdoNet.QuickBooks/Devart.AI.McpServer.AdoNet.QuickBooks.csproj -c ReleaseQuickBooks /p:TargetFramework=net8.0
```
The Devart dotConnect for QuickBooks Online NuGet package is downloaded and restored automatically.

* To build the MCP server with ODBC, select the command based on the bitness of your data source.

For 64-bit data source, run the following command:

```cmd
dotnet publish Devart.AI.McpServer.Odbc/Devart.AI.McpServer.Odbc.QuickBooks/Devart.AI.McpServer.Odbc.QuickBooks.csproj -c ReleaseQuickBooks -r "win-x64" /p:TargetFramework=net8.0
```

For 32-bit data source, run the following command:

```cmd
dotnet publish Devart.AI.McpServer.Odbc/Devart.AI.McpServer.Odbc.QuickBooks/Devart.AI.McpServer.Odbc.QuickBooks.csproj -c ReleaseQuickBooks -r "win-x86" /p:TargetFramework=net8.0
```
>**Note**
>
>The target platform must match the bitness of your ODBC data source.

**Step 3: Configure the database connection for the MCP Server**

1\. Create an `mcpserver.json` configuration file in the directory containing the built MCP Server executable.

2\. In the file, configure the database connection.

* Configure a connection with ADO.NET.

Add the following configuration to the `mcpserver.json` file:

```json
{
  "Connections": [
    {
      "Name": "my_quickbooks",
      "ConnectionString": "Authentication Type=OAuthInteractive;Company Id=your_company_id;License Key=your_license_key;",
      "ProtocolType": "stdio"
    }
  ]
}
```

* Configure a connection with ODBC.

Add the following configuration to the `mcpserver.json` file:

```json
{
  "Connections": [
    {
      "Name": "my_quickbooks",
      "DsnName": "your_dsn_name",
      "ProtocolType": "stdio"
    }
  ]
}
```

* Configure a connection with ODBC using a connection string.

Add the following configuration to the `mcpserver.json` file:

```json
{
  "Connections": [
    {
      "Name": "my_quickbooks",
      "ConnectionString": "Driver={Devart ODBC Driver for QuickBooks Online};Server=localhost;User ID=quickbooks;Password=your_password;Database=your_database;",
      "ProtocolType": "stdio"
    }
  ]
}
```
where:

* `Name` — The connection name.

* `ConnectionString` (applies to ADO.NET) — A database-specific connection string used to establish a connection to the target database.

* `DsnName` (applies to ODBC) — The name of your data source.

* `ProtocolType` — A transport protocol. The possible options are: `stdio` or `http`.

* `HttpPort` (required if `ProtocolType` is set to `http`) — The port number for the `http` protocol. 

**Step 4: Run the MCP server**

After you configure the MCP Server, you can start it. 

>**Note**
>
>This step is required only when `ProtocolType` is configured as `http`. If you use the `stdio` transport protocol, your AI client starts the server automatically.

* To start the server with ADO.NET, run the following command:

```cmd
Devart.AI.McpServer.AdoNet.QuickBooks.exe run my_quickbooks
```

* To start the server with ODBC, run the following command:

```cmd
Devart.AI.McpServer.Odbc.QuickBooks.exe run my_quickbooks
```

where `my_quickbooks` is the name of the ODBC connection.

**Step 5: Integrate with Claude Desktop**

1\. Open `claude_desktop_config.json`, the Claude configuration file.

>**Tip**
>
>If you can't locate the configuration file, it may not exist yet. To create it, open Claude Desktop and navigate to **File** > **Settings** > **Developer**, then click **Edit Config**. The folder with the `claude_desktop_config.json` file opens.

2\. Add one of the following objects, depending on the transport protocol used by MCP Server:

* STDIO

```json
{
  "mcpServers": {
    "devart": {
      "command": "C:\\path\\to\\Devart.AI.McpServer.AdoNet.QuickBooks.exe",
      "args": [
        "run",
        "my_quickbooks"
      ]
    }
  }
}
```

 where:

  * `devart` is the connector name that will appear in Claude Desktop.
  * `C:\\path\\to\\Devart.AI.McpServer.AdoNet.QuickBooks.exe` is the path to the executable file. For an ODBC connection, use `Devart.AI.McpServer.Odbc.QuickBooks.exe`.
  * `my_quickbooks` is the connection name specified in the `mcpserver.json` configuration file.

* **HTTP**

  ```json
    "mcpServers": {
      "devart": {
        "command": "npx",
        "args": [
          "-y",
          "mcp-remote",
          "http://localhost:5000/sse"
        ]
      }
    }
  ```

  where:

  * `devart` is the connector name that will appear in Claude Desktop.
  * `5000` is the MCP Server listening port.

3\. Save the file.

4\. Restart Claude Desktop.

Devart MCP Server for QuickBooks Online is now integrated with Claude, and **devart** appears in the Claude Desktop app in **Customize** > **Connectors**.

You can also [integrate](https://docs.devart.com/mcp/ai-integration/) Devart MCP Server for QuickBooks Online with other AI clients such as Cline, Codex, Cursor, Visual Studio Code, Windsurf, Zed.


## Supported clients

Devart MCP Server for QuickBooks Online supports integration with the following AI clients:

* Visual Studio
* Visual Studio Code
* Claude Desktop
* Cursor
* Codex
* Windsurf
* Cline
* Zed
* ...and other MCP-compatible AI clients

## Typical use cases

Devart MCP Server for QuickBooks Online is a practical fit for teams working with QuickBooks Online as their primary data source.

* **Cash flow and liquidity analysis**  
  Ask questions about current cash position, outstanding invoices, upcoming payments, and bank balances stored in QuickBooks Online.

* **Expense tracking and cost analysis**  
  Analyze expenses by vendor, category, time period, and project to understand cost trends and identify optimization opportunities.

* **Accounts receivable and invoice status**  
  Let business owners and accountants check overdue invoices, customer payment histories, and outstanding receivables from QuickBooks Online.

* **Profit and loss reporting**  
  Generate on-demand P&L summaries, revenue breakdowns, and expense comparisons from QuickBooks Online financial data.

* **Tax preparation data access**  
  Retrieve categorized transaction data, expense summaries, and income records from QuickBooks Online to support tax preparation and review.

* **Payroll and contractor payment history**  
  Query payroll runs, contractor payments, and labor cost data from QuickBooks Online payroll records.

## Licensing and activation

Devart MCP Server for QuickBooks Online is free to use under the [Devart MCP Server License Agreement](https://www.devart.com/mcp/eula.html). See [LICENSE](LICENSE).

To connect to QuickBooks Online, each edition needs a licensed Devart connectivity component. Both are commercial products with a free 30-day trial:

* **ADO.NET edition**—a [dotConnect for QuickBooks Online](https://www.devart.com/dotconnect/quickbooks/?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks) license key, passed in the connection string as `License Key=`. [Get a license key or a trial](https://secure.devart.com/licenses?product=dotconnect/quickbooks&source=activation).
* **ODBC edition**—a license for [Devart ODBC Driver for QuickBooks Online](https://www.devart.com/odbc/quickbooks/?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks). The server installer installs the driver, and the driver's 30-day trial starts automatically. When the trial ends, [buy a license](https://www.devart.com/odbc/quickbooks/ordering.html?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks) and activate the license key in the driver settings.

## Support

* [Documentation](https://docs.devart.com/mcp/)
* [Contact Devart](https://www.devart.com/company/contact.html?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks)
* [Suggest a feature](https://devart.uservoice.com/)
* [Join our forum](https://support.devart.com/portal/en/community/data-connectivity)

## Other Devart connectivity solutions

* [MCP Server Universal](https://github.com/devart-ai-connectivity/devart-mcp-server-universal)
* [ODBC Driver for QuickBooks Online](https://www.devart.com/odbc/quickbooks/?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks)
* [dotConnect ADO.NET Provider for QuickBooks Online](https://www.devart.com/dotconnect/quickbooks/?utm_source=github&utm_medium=readme&utm_campaign=mcp-quickbooks)
