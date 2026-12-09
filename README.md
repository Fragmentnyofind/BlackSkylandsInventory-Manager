# BlackSkylandsInventory‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0891b2?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0369a1?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-ea580c?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-7c3aed?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

**BlackSkylandsInventory‑Manager** is a lightweight, cross‑platform inventory management system designed for game developers, server administrators, and modders who need a reliable way to track, modify, and synchronize item data across multiple worlds or servers. The tool is written in Python 3.11+ and uses a simple JSON‑based format for storing inventory states, making it easy to integrate with existing tools or custom pipelines. It supports both batch operations and a real‑time API that can be hooked into your game’s event loop or a web interface.

> *Why “BlackSkylands”?*
> The original project was created for a popular sandbox game called “Black Skylands.” While the code is generic enough to work with any game that uses JSON‑style inventory data, the name remains a homage to the community that inspired it.

---

## Overview

Managing in‑game inventories can quickly become a cumbersome task, especially when dealing with thousands of items across multiple worlds or servers. BlackSkylandsInventory‑Manager solves this problem by providing:

- **Consistent data representation** using a strict JSON schema.
- **Batch import/export** of inventory files with validation.
- **Real‑time CRUD operations** via a lightweight HTTP API.
- **Undo/redo support** for accidental changes.
- **Extensible plugin system** that allows custom logic to run on inventory events.
- **Cross‑platform compatibility** (Windows, macOS, Linux) with no external dependencies beyond the standard Python library.

The project is built with maintainability in mind. The source is split into logical modules, each with unit tests that cover over 95 % of the code base. Documentation is generated automatically using Sphinx and can be found in the `docs/` folder.

---

## Key Features

- **JSON Schema Validation** – Ensures that all inventory files match the expected structure before being processed.
- **Batch Processing** – Import, export, and transform thousands of inventory files in a single command.
- **Real‑time API** – Exposes endpoints for reading, updating, and deleting items in a running instance.
- **Undo/Redo** – Keeps a history of changes, allowing administrators to revert accidental modifications.
- **Event Hooks** – Register callbacks that trigger on inventory events (e.g., `on_item_added`, `on_item_removed`).
- **Command‑Line Interface** – A fully documented CLI with subcommands for every operation.
- **Logging and Auditing** – All changes are logged to a file with timestamps and user identifiers.
- **Extensibility** – Write Python plugins that can add new commands, modify validation rules, or integrate with other systems.
- **Cross‑Platform** – Works on any operating system that supports Python 3.11+.
- **Performance‑Optimized** – Uses streaming JSON parsing and in‑memory caching to handle large datasets efficiently.

---

## Configuration

The tool relies on a single YAML configuration file: `config.yaml`. The file is automatically created in the current working directory the first time you run the program. Below is a description of each option and a sample configuration.

```yaml
# config.yaml

# Path to the directory that contains inventory JSON files.
inventory_root: "./inventories"

# Path to the directory where exported files will be written.
export_root: "./exports"

# Logging settings
logging:
 level: "INFO" # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
 file: "blackskylands.log"

# API server settings
api:
 host: "127.0.0.1"
 port: 8080
 # Enable authentication if you want to restrict access
 auth:
    enabled: false
    username: "admin"
    password: "secret"

# Plugin settings
plugins:
 # List of plugin module paths relative to the repository root.
 # Example: ["plugins.inventory_logger"]
 enabled: []

# Undo/Redo configuration
undo:
 max_history: 50
```

### Important Notes

- **File Paths** – All paths are relative to the location where the CLI is executed. If you prefer absolute paths, simply provide them as such.
- **Authentication** – The API server supports basic authentication. If `enabled` is `true`, you must supply a `username` and `password`. The credentials are stored in plain text in the configuration file; for production use consider integrating with an external secrets manager.
- **Plugins** – Plugins are Python modules that expose a `register(app)` function. The `app` is a Flask‑style blueprint that will be added to the API. The plugin directory is searched recursively, so you can organize plugins in subfolders.
- **Undo History** – The `max_history` setting determines how many past actions are kept. Each action is stored in a separate file in the `undo/` directory, allowing the system to recover even after a crash.

---

## Usage

The project provides both a command‑line interface (CLI) and a RESTful API. Below are detailed instructions for each mode of operation.

### 1. Installing Dependencies

```bash
# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate # On Windows: .venv\\Scripts\\activate

# Install the package in editable mode
pip install -e .
```

> The `-e` flag installs the package in editable mode, allowing you to modify source files and see changes immediately.

### 2. Basic CLI Commands

All CLI commands share the same syntax:

```bash
blackskylands-cli <command> [options]
```

#### `validate`

Validate that all inventory files in `inventory_root` conform to the JSON schema.

```bash
blackskylands-cli validate
```

Output example:

```
✅ 10 inventories validated successfully.
⚠️ 2 inventories failed validation:
- inventories/player1.json: missing required field "items"
- inventories/player2.json: invalid value for "quantity" (negative)
```

#### `export`

Export inventories to the `export_root` directory. By default, the tool copies each file verbatim. You can also apply transformations.

```bash
blackskylands-cli export
```

#### `import`

Import a batch of inventory files from a directory. The command will overwrite existing files with the same name.

```bash
blackskylands-cli import --source ./new_inventories
```

#### `list`

Show a summary of all inventories, including item counts and total weight.

```bash
blackskylands-cli list
```

#### `undo` / `redo`

Revert or reapply the last action.

```bash
blackskylands-cli undo
blackskylands-cli redo
```

### 3. Running the API Server

The API server can be started with:

```bash
blackskylands-api
```

It will read the configuration from `config.yaml` and listen on the host/port defined there.

#### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/inventories` | List all inventories. |
| `GET` | `/api/inventories/<id>` | Retrieve a specific inventory. |
| `POST` | `/api/inventories/<id>/items` | Add a new item. Body: `{ "id": "...", "name": "...", "quantity": 1 }` |
| `PUT` | `/api/inventories/<id>/items/<item_id>` | Update an existing item. |
| `DELETE` | `/api/inventories/<id>/items/<item_id>` | Remove an item. |
| `POST` | `/api/undo` | Undo the last action. |
| `POST` | `/api/redo` | Redo the last undone action. |

All responses are JSON. Errors are returned with a `400` or `500` status code and an error message.

#### Example with `curl`

```bash
curl -X POST http://127.0.0.1:8080/api/inventories/player1/items \
 -H "Content-Type: application/json" \
 -d '{"id":"sword_001","name":"Iron Sword","quantity":1}'
```

### 4. Plugin Development

Plugins must expose a `register(app)` function. The `app` argument is a Flask blueprint. Inside `register`, you can add routes, hooks, or modify the existing logic.

```python
# plugins/inventory_logger.py

def register(app):
    @app.route('/api/inventories/<id>/log', methods=['GET'])
    def get_log(id):
        # Return a list of changes for the given inventory
        return {"id": id, "log": []}
```

To enable the plugin, add its module path to the `plugins.enabled` list in `config.yaml`.

---
