# Odoo Source Debug Env

A source-based Odoo development environment running in Docker with PostgreSQL and Visual Studio Code debugging support.

Unlike the official Odoo Docker image, this environment runs Odoo directly from source code, making it possible to place breakpoints anywhere in the framework and inspect its internals.

## Features

* Source-based Odoo execution
* Dockerized development environment
* PostgreSQL database
* VS Code remote debugging with debugpy
* Persistent database and filestore volumes
* Dedicated custom addons directory

## Quick Start

Clone this repository:

```bash
git clone https://github.com/dnllromao/odoo-source-debug-env.git
cd odoo-source-debug-env
```

Clone Odoo:

```bash
git clone https://github.com/odoo/odoo.git odoo
```

Create the configuration file:

```bash
cp config/odoo.conf.dist config/odoo.conf
```

Create the PostgreSQL password file:

```bash
echo "odoo" > odoo_pg_pass
```

Build and start the environment:

```bash
docker compose up --build -d
```

Open:

```text
http://localhost:8069
```

Login with:

```text
Email: admin
Password: admin
```

## Debugging

Open the project in Visual Studio Code.

Navigate to:

```text
Run → Start Debugging
```

You can now place breakpoints anywhere inside:

```text
odoo/
custom-addons/
```

and inspect the execution flow of the Odoo framework.

## Custom Addons

Create custom modules inside:

```text
custom-addons/
```

Example:

```text
custom-addons/
└── estate/
    ├── __init__.py
    ├── __manifest__.py
    └── models/
```

After creating a new module, restart Odoo:

```bash
docker compose restart web
```

Enable Developer Mode:

Settings → Developer Tools → Activate the developer mode

Then update the applications list:

Apps → Update Apps List

Your custom module should now be available in the Apps menu.

## Why This Project Exists

This environment was created to learn and explore Odoo internals, including:

* HTTP request lifecycle
* ORM internals
* Model inheritance
* Computed fields
* Module loading
* Environment (`env`) management
* SQL query generation

By running Odoo directly from source code, developers can inspect and debug every layer of the framework.

## Screenshot

VS Code attached to Odoo with a breakpoint inside odoo/odoo/http.py.

![VS Code debugging Odoo](docs/screenshot_vscode_debugging-odoo.png)

## License

This repository contains only the development environment.

Odoo Community Edition remains licensed under its respective license.
