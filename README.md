# mcp-us-weather

`mcp-us-weather` is a Model Context Protocol (MCP) server that provides US weather data and alerts by integrating with the National Weather Service (NWS) API. It exposes tools for retrieving weather alerts by state and weather forecasts by latitude/longitude, making it easy to build weather-aware applications or agents.

## Features

- Get active weather alerts for any US state (by two-letter code)
- Retrieve detailed weather forecasts for any location (by latitude/longitude)
- Built with [FastMCP](https://github.com/paulbricman/fastmcp) and [httpx](https://www.python-httpx.org/)

## Installation

1. **Clone the repository:**
   ```sh
   git clone <your-repo-url>
   cd mcp_us_weather
   ```
2. **Install dependencies:**
   ```sh
   pip install -r requirements.txt
   # or, if using PEP 621/pyproject.toml:
   pip install .
   ```
   Requires Python 3.12+

## Usage

Run the MCP server:

```sh
python main.py
```

The server will start and listen for MCP requests (default: stdio transport).

### Available Tools

#### 1. `get_alerts(state: str) -> str`

Get active weather alerts for a US state.

**Arguments:**

- `state`: Two-letter US state code (e.g., `CA`, `NY`)

**Returns:**

- A formatted string with all active alerts, or a message if none are found.

#### 2. `get_forecast(latitude: float, longitude: float) -> str`

Get a weather forecast for a specific location.

**Arguments:**

- `latitude`: Latitude of the location
- `longitude`: Longitude of the location

**Returns:**

- A formatted string with the next 5 forecast periods for the location.

## Example

**Get alerts for California:**

```python
from mcp_client import call_tool
result = call_tool('get_alerts', state='CA')
print(result)
```

**Get forecast for New York City:**

```python
from mcp_client import call_tool
result = call_tool('get_forecast', latitude=40.7128, longitude=-74.0060)
print(result)
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
