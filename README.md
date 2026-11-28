# OpenSCAD Model Context Protocol (MCP) Server

A local Model Context Protocol (MCP) server written in Python using FastMCP (`mcp` 1.x). This server enables AI assistants (such as Claude, Gemini, Antigravity, and VS Code Copilot) to interact directly with a local installation of OpenSCAD to write, inspect, edit, validate, and render parametric 3D models.

> [!WARNING]
> This project is mostly AI-generated. Implementations should be taken with a grain of salt, but Pull Requests (PRs) are welcome!

```text
                       ┌─────────────────────┐
                       │    AI Assistant     │
                       └──────────┬──────────┘
                                  │ stdio JSON-RPC
                                  ▼
┌───────────────────────────────────────────────────────────────────┐
│                    OpenSCAD MCP Server (Python)                   │
│  ┌────────────────┐    ┌─────────────┐    ┌────────────────────┐  │
│  │ scad_parser.py │◄───│  server.py  │───►│ openscad_runner.py │  │
│  │  (Customizer)  │    └──────┬──────┘    └─────────┬──────────┘  │
│  └────────────────┘           │                     │             │
└───────────────────────────────┼─────────────────────┼─────────────┘
                                │                     │
                                ▼                     ▼
                    ┌──────────────────────┐  ┌────────────────┐
                    │   Workspace Files    │  │  OpenSCAD CLI  │
                    │ (.scad/.stl/exports) │  │  (Subprocess)  │
                    └──────────────────────┘  └────────────────┘
```

## Features

1. **Parametric Modeling Control**: Create, list, and edit `.scad` model files directly from LLM contexts.
2. **Visual Feedback (Previews)**: Renders 3D models into PNG images and returns them directly to the AI assistant so it can visually inspect its designs.
3. **Customizer Support**: Parses `.scad` files to extract Customizer parameters, sections, numeric ranges/sliders, and dropdown options, as well as top-level modules and functions.
4. **Syntax Validation**: Checks `.scad` files or raw code snippets for syntax errors and warnings without running a full render.
5. **Multi-Format & Batch Export**: Exports models to `stl`, `3mf`, `amf`, `off`, `dxf`, `svg`, or `png`, and batch-exports multiple parameter sets in a single run.
6. **Workspace Path Checks**: Validates that file and export paths resolve inside the active `workspace_dir`. This guards against accidental `../` traversal and stray absolute paths, though it is not a hard security sandbox—clients can override `workspace_dir` and `openscad_path` at runtime, and symlinks inside the workspace are not resolved.

---

## Prerequisites

- **Python 3.10+**
- **OpenSCAD (2021.01 or newer)**
  - *Windows*: Install OpenSCAD (default expected path: `C:\Program Files\OpenSCAD\openscad.com`).
  - *macOS*: Install OpenSCAD so `openscad` is on your `PATH`, or install the app bundle at `/Applications/OpenSCAD.app` (auto-detected at `/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD`).
  - *Linux*: Install `openscad` and ensure it is on your `PATH`.

---

## Installation

1. Clone the repository and navigate to the project folder:
   ```bash
   git clone https://github.com/ClemensSchartmueller/openscad-mcp-server.git
   cd openscad-mcp-server
   ```

2. Set up a virtual environment and install dependencies:

   **macOS / Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

   **Windows (PowerShell):**
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
   *(If PowerShell blocks `Activate.ps1` due to execution policy, run `Set-ExecutionPolicy -Scope Process RemoteSigned` first.)*

---

## Configuration

The server supports configuration via environment variables. You can copy `.env.example` to `.env` for local runs:

- `OPENSCAD_PATH`: Optional override for the OpenSCAD executable. Defaults to `C:\Program Files\OpenSCAD\openscad.com` on Windows, `openscad` on `PATH` on macOS/Linux, and falls back to `/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD` on macOS. An empty value falls back to the platform default.
- `OPENSCAD_WORKSPACE`: Working directory for reading/writing `.scad` files and exports. Defaults to `~/openscad-workspace` when unset (an empty value resolves to the current working directory) and is created automatically if missing.
- `OPENSCAD_TIMEOUT`: Subprocess timeout in seconds for OpenSCAD commands. Defaults to `120`.

> [!NOTE]
> `config.py` loads `.env` by searching upward from its own directory (the repository root), so it is found regardless of the client's working directory. Environment variables set in your MCP client's `env` block take precedence over `.env` (useful when running multiple configurations).

### Dynamic Runtime Overrides
The server also lets clients inspect or update settings at runtime with `configure_server` (changes are in-memory only and reset when the server restarts). File tools (`create_scad`, `edit_scad`, `list_models`, `get_parameters`) accept an optional `workspace_dir` override, and validation/render/export tools (`validate_scad`, `render_preview`, `render_stl`, `export_model`, `batch_export`) accept both `workspace_dir` and `openscad_path` overrides.

---

## Integrating with AI Clients

**Path conventions for the snippets below:**
- Replace `/path/to/openscad-mcp-server` with the absolute path to your cloned repository.
- On **Windows**, use `C:\\path\\to\\openscad-mcp-server\\.venv\\Scripts\\python.exe` and `C:\\path\\to\\openscad-mcp-server\\server.py` (escaping backslashes in JSON).
- `OPENSCAD_PATH` only needs to be added to `env` if OpenSCAD is not in its default location or on `PATH` (on Windows, point to `openscad.com` rather than `openscad.exe`).
- `OPENSCAD_WORKSPACE` is optional and defaults to `~/openscad-workspace`.

### Antigravity
Add the following under `"mcpServers"` in `~/.gemini/config/mcp_config.json` (global across Antigravity App, Antigravity IDE, and Antigravity CLI) or `<workspace>/.agents/mcp_config.json` (workspace-local):

```json
{
  "mcpServers": {
    "openscad": {
      "command": "/path/to/openscad-mcp-server/.venv/bin/python",
      "args": ["/path/to/openscad-mcp-server/server.py"],
      "env": {
        "OPENSCAD_WORKSPACE": "/path/to/openscad-workspace"
      }
    }
  }
}
```

### Claude Desktop
Add the following to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "openscad": {
      "command": "/path/to/openscad-mcp-server/.venv/bin/python",
      "args": ["/path/to/openscad-mcp-server/server.py"],
      "env": {
        "OPENSCAD_WORKSPACE": "/path/to/openscad-workspace"
      }
    }
  }
}
```

### Claude Code
Register the server via the CLI (keep `--transport stdio` between `--env` and `openscad` so `--env` does not consume the server name):

```bash
claude mcp add \
  --env OPENSCAD_WORKSPACE=/path/to/openscad-workspace \
  --transport stdio openscad \
  -- /path/to/openscad-mcp-server/.venv/bin/python /path/to/openscad-mcp-server/server.py
```

For personal setups with machine-specific absolute paths, pass `--scope user` or `--scope local`. If you prefer a shared project configuration, define it in `.mcp.json` at your repository root:

```json
{
  "mcpServers": {
    "openscad": {
      "type": "stdio",
      "command": "/path/to/openscad-mcp-server/.venv/bin/python",
      "args": ["/path/to/openscad-mcp-server/server.py"],
      "env": {
        "OPENSCAD_WORKSPACE": "/path/to/openscad-workspace"
      }
    }
  }
}
```

### Gemini CLI
Add the following to `~/.gemini/settings.json` (global) or `.gemini/settings.json` (project-scoped):

```json
{
  "mcpServers": {
    "openscad": {
      "command": "/path/to/openscad-mcp-server/.venv/bin/python",
      "args": ["/path/to/openscad-mcp-server/server.py"],
      "env": {
        "OPENSCAD_WORKSPACE": "/path/to/openscad-workspace"
      }
    }
  }
}
```

### VS Code (Copilot)
Add the following to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "openscad": {
      "type": "stdio",
      "command": "/path/to/openscad-mcp-server/.venv/bin/python",
      "args": ["/path/to/openscad-mcp-server/server.py"],
      "env": {
        "OPENSCAD_WORKSPACE": "/path/to/openscad-workspace"
      }
    }
  }
}
```

---

## Tool Reference

The OpenSCAD MCP server exposes the following tools:

| Tool Name | Parameters | Description |
|---|---|---|
| `configure_server` | `openscad_path?`, `workspace_dir?`, `render_timeout?` | Gets or sets current OpenSCAD path, workspace directory, and render timeout (in-memory only). |
| `create_scad` | `filename`, `code`, `overwrite?` (`false`), `workspace_dir?` | Creates a new `.scad` file. Adds `.scad` extension automatically if omitted. |
| `edit_scad` | `filepath`, `code`, `workspace_dir?` | Overwrites code in an existing `.scad` file. |
| `list_models` | `pattern?`, `workspace_dir?` | Recursively lists `.scad` files in the workspace (with size and last-modified metadata); `pattern` filters by case-insensitive glob or substring. |
| `get_parameters` | `filepath`, `workspace_dir?` | Parses Customizer variables, modules, and functions from a `.scad` file. |
| `validate_scad` | `filepath?`, `code?`, `openscad_path?`, `workspace_dir?` | Runs an OpenSCAD CSG export check to detect syntax errors and warnings. Pass `filepath` or raw `code` (raw `code` is written to a temporary `.scad` file in the workspace and removed afterward; `filepath` takes precedence if both are provided). |
| `render_preview` | `filepath`, `width?` (`800`), `height?` (`600`), `camera?`, `colorscheme?` (`"Cornfield"`), `variables?`, `openscad_path?`, `workspace_dir?` | Renders a PNG preview of the model and returns it as an image content block. |
| `render_stl` | `filepath`, `output_path?`, `variables?`, `openscad_path?`, `workspace_dir?` | Renders a `.scad` file to STL format. |
| `export_model` | `filepath`, `format`, `output_path?`, `variables?`, `openscad_path?`, `workspace_dir?` | Exports to `stl`, `3mf`, `amf`, `off`, `dxf`, `svg`, or `png` (PNG exports render at 800×600 with `--viewall`/`--autocenter`). |
| `batch_export` | `filepath`, `parameter_sets`, `format?` (`"stl"`), `openscad_path?`, `workspace_dir?` | Exports multiple files next to the source `.scad` from a list of parameter dictionaries, naming outputs from up to the first 3 variables (PNG exports render at 800×600 with `--viewall`/`--autocenter`). |

---

## Running Tests

Run from the repository root to verify everything works (live integration tests run automatically when OpenSCAD is installed and are skipped otherwise):

**macOS / Linux:**
```bash
.venv/bin/python -m pytest tests/ -v
```

**Windows (PowerShell):**
```powershell
.venv\Scripts\python -m pytest tests/ -v
```

---

## Interactive Debugging

Run from the repository root to test the tools interactively using the MCP Inspector (requires Node.js / `npx`):

**macOS / Linux:**
```bash
npx @modelcontextprotocol/inspector .venv/bin/python server.py
```

**Windows (PowerShell):**
```powershell
npx @modelcontextprotocol/inspector .venv\Scripts\python server.py
```

This launches a web console where you can call all tools and inspect their outputs (including PNG preview renders).

---

## Troubleshooting

- **OpenSCAD executable not found**:
  - *macOS / Linux*: Ensure `openscad` is installed and on your `PATH`, or set `OPENSCAD_PATH` (for example `/Applications/OpenSCAD.app/Contents/MacOS/OpenSCAD` on macOS) in `.env` or your client's `env` block.
  - *Windows*: Set `OPENSCAD_PATH` pointing to `openscad.com` (rather than `openscad.exe`) so console output and compiler errors are captured properly.
- **Access denied**:
  - All file and output paths must resolve inside the active `workspace_dir`. Both relative traversal (such as `../`) and absolute paths outside `workspace_dir` are rejected with an `Access denied` error message (note that symlinks inside the workspace are not resolved). Keep files inside the configured workspace, pass `workspace_dir`, or update it with `configure_server`.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
