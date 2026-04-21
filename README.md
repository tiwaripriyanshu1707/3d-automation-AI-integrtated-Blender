# Blender MCP

Blender MCP connects Blender to MCP-compatible AI clients through a local socket bridge.

The project has two parts:
- Blender addon: runs inside Blender and executes scene commands.
- MCP server: exposes Blender tools over the Model Context Protocol.

## What You Can Do

- Inspect the current scene and objects.
- Create or modify Blender content through MCP tools.
- Capture Blender viewport screenshots.
- Execute Python code in Blender.
- Optionally use integrations for:
  - PolyHaven (assets, HDRIs, textures)
  - Sketchfab (search and download models)
  - Hyper3D Rodin (AI-generated models)

## Project Structure

- addon.py: Blender addon (socket server + command handlers)
- src/blender_mcp/server.py: MCP server and tool definitions
- src/blender_mcp/__init__.py: package exports
- main.py: package entry wrapper
- pyproject.toml: package metadata and dependencies

## Requirements

- Blender 3.0+
- Python 3.10+
- uv (recommended) or pip

## Install

### Option A: Local development install (recommended)

1. Install dependencies:

```bash
uv sync
```

2. Run MCP server:

```bash
uv run blender-mcp
```

### Option B: Editable install with pip

```bash
pip install -e .
blender-mcp
```

## Blender Addon Setup

1. Open Blender.
2. Go to Edit > Preferences > Add-ons.
3. Click Install and select addon.py from this repository.
4. Enable the addon named Blender MCP.
5. Open the 3D View sidebar and find the BlenderMCP panel.
6. Click Connect to Claude to start the local socket listener.

## MCP Client Setup

Configure your MCP client to run this server command:

```json
{
  "mcpServers": {
    "blender": {
      "command": "uv",
      "args": ["run", "blender-mcp"]
    }
  }
}
```

If you are using an already published package flow, you can use uvx blender-mcp instead.

## Typical Workflow

1. Start Blender and enable the addon connection.
2. Start the MCP server.
3. Open your MCP client and use Blender tools.
4. Ask for scene inspection first, then apply modeling/material changes step by step.

## Main MCP Tools (High-level)

- Scene and object inspection:
  - get_scene_info
  - get_object_info
- Visual capture:
  - get_viewport_screenshot
- Direct scripting:
  - execute_blender_code
- Optional asset/model tools:
  - PolyHaven tools
  - Sketchfab tools
  - Hyper3D Rodin tools

## Troubleshooting

- If connection fails, make sure Blender addon server is running before calling MCP tools.
- If MCP server cannot connect, verify host/port are localhost:9876.
- If requests time out, retry with smaller tasks.
- If optional integrations fail, verify their keys/settings in Blender addon options.

## Maintainer

- GitHub: tiwaripriyanshu1707
- Email: tiwarisatish711@gmail.com
