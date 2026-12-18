# Jiwa MCP Server

Jiwa MCP Server is a .NET 10 [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) for the ERP system [Jiwa](https://jiwa.com.au) . It exposes Jiwa business operations as MCP tools, adds a deterministic tool-routing pipeline for agent scenarios, supports document upload/download and export flows, and can be extended with runtime-loaded plugins.

## Table of Contents

- [Projects](#projects)
- [Features](#features)
- [Requirements](#requirements)
- [Configuration](#configuration)
  - [Core settings](#core-settings)
  - [Plugin settings](#plugin-settings)
  - [Local file system settings](#local-file-system-settings)
  - [Document processing settings](#document-processing-settings)
- [Running locally](#running-locally)
- [Deploying to a Server](#deploying-to-a-server)
  - [Windows (as a Windows Service)](#windows-as-a-windows-service)
  - [Linux (as a systemd service)](#linux-as-a-systemd-service)
  - [Behind a Reverse Proxy (nginx / IIS)](#behind-a-reverse-proxy-nginx--iis)
- [HTTP endpoints](#http-endpoints)
- [Request notes](#request-notes)
- [Tool routing](#tool-routing)
- [Plugins](#plugins)
- [Testing](#testing)
- [Notes](#notes)

## Projects

| Project | Purpose |
| --- | --- |
| `JiwaMcpServer` | Main ASP.NET Core MCP server and HTTP endpoints |
| `JiwaMcpServer.Tests` | xUnit test suite for routing, catalog, document, and tool behavior |
| `JiwaMcpServerSamplePlugin` | Example plugin assembly showing custom tools and routing overrides |

## Features

- MCP server hosted over HTTP transport
- Jiwa tool domains for customers, inventory/products, creditor purchases, and documents
- Deterministic routing pipeline for selecting the right tools from user prompts
- Conversation context update endpoint for follow-up routing
- Temporary file upload/download endpoints for document workflows
- Local filesystem access restricted to configured allow-listed roots
- Runtime plugin loading for additional tools and tool-selection overrides

## Requirements

- .NET SDK 10.0
- A reachable Jiwa API endpoint
- A Jiwa API key for authenticated requests
- Windows if you want to run it as a Windows Service

## Configuration

The main configuration lives in `JiwaMcpServer\appsettings.json`.

### Core settings

| Key | Description |
| --- | --- |
| `JiwaAPIURL` | Base URL for the Jiwa API |
| `JiwaAPIKey` | Default Jiwa API key used by the server |
| `PageSize` | Default page size for paged query tools |

### Plugin settings

| Key | Description |
| --- | --- |
| `Plugins:Enabled` | Enables or disables plugin loading |
| `Plugins:Folder` | Folder scanned for plugin `.dll` files |
| `Plugins:Assemblies` | Additional plugin assembly paths to load |

### Local file system settings

| Key | Description |
| --- | --- |
| `LocalFileSystem:AllowedRoots` | Absolute paths that document tools may read/write within |
| `LocalFileSystem:MaxReadBytes` | Maximum bytes returned from one local file read |
| `LocalFileSystem:MaxWriteBytes` | Maximum UTF-8 bytes written in one local file save |

### Document processing settings

| Key | Description |
| --- | --- |
| `DocumentProcessing:MaxUploadSizeMB` | Maximum upload size for temporary file storage |
| `DocumentProcessing:TempFolder` | Folder used for uploaded/generated temporary files |
| `DocumentProcessing:RetentionHours` | Retention window before cleanup removes temp files |

## Running locally

1. Update `JiwaMcpServer\appsettings.json` with your Jiwa API URL and any required local settings.
2. From the repository root, run:

```powershell
dotnet run --project .\JiwaMcpServer\JiwaMcpServer.csproj
```

The server exposes its MCP endpoint at `/mcp`.

## Deploying to a Server

### Windows (as a Windows Service)

1. Publish the application:
   ```powershell
   dotnet publish -c Release -r win-x64 --self-contained true -o C:\Services\JiwaMcpServer
   ```

2. Copy and edit `appsettings.json` in the publish folder with your settings.

3. Register as a Windows Service:
   ```powershell
   sc.exe create JiwaMcpServer binPath="C:\Services\JiwaMcpServer\JiwaMcpServer.exe" start=auto
   sc.exe start JiwaMcpServer
   ```

### Linux (as a systemd service)

1. Publish the application:
   ```bash
   dotnet publish -c Release -r linux-x64 --self-contained true -o /opt/jiwamcpserver
   ```

2. Edit `/opt/jiwamcpserver/appsettings.json` with your settings.

3. Create a systemd unit file at `/etc/systemd/system/jiwamcpserver.service`:
   ```ini
   [Unit]
   Description=Jiwa MCP Server
   After=network.target

   [Service]
   WorkingDirectory=/opt/jiwamcpserver
   ExecStart=/opt/jiwamcpserver/JiwaMcpServer
   Restart=always
   RestartSec=10
   Environment=ASPNETCORE_ENVIRONMENT=Production
   Environment=ASPNETCORE_URLS=http://0.0.0.0:5000

   [Install]
   WantedBy=multi-user.target
   ```

4. Enable and start the service:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable jiwamcpserver
   sudo systemctl start jiwamcpserver
   ```

### Behind a Reverse Proxy (nginx / IIS)

When hosting behind a reverse proxy, configure it to forward requests to the MCP endpoint. Example nginx snippet:

```nginx
location /mcp {
    proxy_pass         http://localhost:5000/mcp;
    proxy_http_version 1.1;
    proxy_set_header   Upgrade $http_upgrade;
    proxy_set_header   Connection keep-alive;
    proxy_set_header   Host $host;
    proxy_cache_bypass $http_upgrade;
    proxy_buffering    off;
}
```

> **Tip:** Disable proxy response buffering (`proxy_buffering off`) to ensure streaming responses are forwarded immediately to the client.

## HTTP endpoints

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/mcp` | MCP over HTTP | Main MCP transport endpoint |
| `/agent/tools/route` | `POST` | Returns a shortlisted/ranked tool route for a prompt |
| `/mcp/route` | `POST` | Alias for tool routing |
| `/agent/tools/context` | `POST` | Updates routing context from tool execution results |
| `/mcp/context` | `POST` | Alias for context updates |
| `/files/upload` | `POST` | Uploads a temporary file and returns a `FileId` |
| `/files/{fileId}` | `GET` | Downloads a previously stored temporary file |

## Request notes

- The server accepts an `X-Jiwa-API-Key` request header and uses it for the current request.
- CORS is configured with an open policy by default.
- Uploaded files can be sent either as `multipart/form-data` or as a raw body with an `X-File-Name` header.

## Tool routing

The routing pipeline is registered through `AddJiwaAgentPipeline(...)` and includes:

- tool discovery and catalog construction
- intent extraction
- domain resolution
- context-aware shortlist generation
- schema resolution for selected tools
- optional selection overrides discovered from loaded assemblies

This is what powers endpoints such as `/agent/tools/route` and follow-up context handling via `/agent/tools/context`.

## Plugins

Plugins can contribute additional MCP tools and `IToolSelectionOverride` implementations. The sample plugin project demonstrates both:

- `SamplePluginTools` adds a diagnostic MCP tool
- `SampleToolSelectionOverride` shows how a plugin can influence shortlist ordering

To use a plugin, build it and place the resulting `.dll` in the configured plugin folder or list it under `Plugins:Assemblies`.

## Testing

Run the test suite from the repository root:

```powershell
dotnet test .\JiwaMcpServer.Tests\JiwaMcpServer.Tests.csproj
```

## Notes

- The main application is configured with `UseWindowsService()`, but it can still be run directly during development.
- If `LocalFileSystem:AllowedRoots` is empty, local file access features are disabled.
