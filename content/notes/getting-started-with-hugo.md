---
title: "Getting Started with Hugo"
date: 2026-03-01T10:00:00+09:00
description: "A quick guide to setting up a Hugo static site for personal notes."
tags: ["hugo", "tutorial"]
draft: false
---

## Why Hugo?

Hugo is one of the most popular open-source static site generators. It's fast, flexible, and ideal for building personal websites and blogs.

### Key Features

- **Blazing fast builds** — Hugo builds sites in milliseconds
- **Markdown-first** — Write content in plain markdown files
- **No dependencies** — Single binary, no runtime required
- **Built-in features** — Pagination, taxonomies, menus, and more

### Quick Start

```bash
# Install Hugo
brew install hugo

# Create a new site
hugo new site my-site

# Add content
hugo new content notes/my-first-post.md

# Start dev server
hugo server -D
```

### Directory Structure

| Directory  | Purpose              |
|------------|----------------------|
| `content/` | Markdown files       |
| `layouts/` | HTML templates       |
| `static/`  | CSS, JS, images      |
| `docs/`    | Build output         |

> Hugo makes it simple to go from markdown files to a fully functional website.
