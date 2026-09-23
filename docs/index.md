# LinkNet docs

A lightweight, self-hosted web app that aggregates your links into a single
hub.

## Overview

LinkNet supports any link type with custom icons, a responsive layout, and a
professional animated design with a verified checkmark. Set it up in minutes —
no database, no build step.

## Features

- Support for any link plus custom link icons
- Easy and quick setup
- Responsive layout
- Sleek animation
- Professional design
- Verified checkmark

## Quickstart

```bash
git clone https://github.com/charudatta10/link-net.git
cd link-net
uv sync          # or: pip install -e .
poe run
```

Open http://127.0.0.1:5000 in your browser. Add any link, pick a custom icon,
and customize the link color from the app.

## Testing

```bash
uv run python -m unittest discover -s tests
```

## See also

- Main project [README](../readme.md)
- [Changelog](../CHANGELOG.md)