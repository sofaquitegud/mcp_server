# MCP Weather Server

A Model Context Protocol (MCP) server that provides weather data using the National Weather Service API. Built with FastMCP and Python.

## Features

This MCP server exposes two tools for weather information:

### 🚨 `get_alerts`
Get active weather alerts for any US state.

**Parameters:**
- `state` (string): Two-letter US state code (e.g., "CA", "NY", "TX")

**Returns:** Formatted weather alerts including event type, affected area, severity, description, and instructions.

### 🌤️ `get_forecast`
Get detailed weather forecast for a specific location.

**Parameters:**
- `latitude` (float): Latitude coordinate
- `longitude` (float): Longitude coordinate

**Returns:** 5-period weather forecast with temperature, wind conditions, and detailed forecast text.

## Prerequisites

- Python 3.13 or higher
- [uv](https://github.com/astral-sh/uv) package manager

## Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/mcp_server.git
cd mcp_server
```

2. Create and activate a virtual environment:
```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
uv sync
```

## Usage

### Running the Server

Run the MCP server directly:
```bash
python weather.py
```

The server runs with stdio transport by default, making it compatible with MCP clients like Claude Desktop.

### Testing with MCP Inspector

You can test the server using the MCP Inspector tool:
```bash
npx @modelcontextprotocol/inspector python weather.py
```

This opens a web interface where you can:
- View available tools
- Test tool calls interactively
- Inspect request/response messages

### Configuring with Claude Desktop

To use this server with Claude Desktop, add it to your Claude configuration file:

**On macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

**On Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "weather": {
      "command": "python",
      "args": ["/absolute/path/to/weather.py"]
    }
  }
}
```

After configuration, restart Claude Desktop and the weather tools will be available in your conversations.

## Example Usage

Once connected to an MCP client, you can use the tools like this:

**Get alerts for California:**
```
get_alerts(state="CA")
```

**Get forecast for San Francisco:**
```
get_forecast(latitude=37.7749, longitude=-122.4194)
```

## Data Source

This server uses the [National Weather Service API](https://www.weather.gov/documentation/services-web-api), which provides:
- Real-time weather alerts
- Detailed forecasts for US locations
- No API key required
- Free for public use

## Project Structure

```
.
├── weather.py          # Main MCP server implementation
├── pyproject.toml      # Project dependencies and metadata
├── uv.lock            # Locked dependency versions
└── README.md          # This file
```

## Dependencies

- **[FastMCP](https://github.com/jlowin/fastmcp)**: Fast, Pythonic way to build MCP servers
- **[httpx](https://www.python-httpx.org/)**: Modern async HTTP client for API requests

## License

MIT

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.
