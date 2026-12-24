# Contributing

## Rules

- Do not rename/move any files or directories
- File names should reflect the content, and should be short and less specific so later changes won't misrepresent the URL
- Internal folder structure need not to be exactly the same as the navigation

## Local setup

This site is built with [Zensical](https://zensical.org), the modern successor to MkDocs Material.

1. Install Python 3.11 or newer.
2. Install Zensical, pinned to the same version used in CI:
   ```bash
   pip install zensical==0.1.7
   ```
3. Preview the site locally with live reload:
   ```bash
   zensical serve
   ```
4. Build the static site (output is written to `site/`):
   ```bash
   zensical build --clean
   ```

## Writing help

### Admonition Blocks

#### Types

* **`note`**
* **`abstract`** (Aliases: `summary`, `tldr`)
* **`info`** (Alias: `todo`)
* **`tip`** (Aliases: `hint`, `important`)
* **`success`** (Aliases: `check`, `done`)
* **`question`** (Aliases: `help`, `faq`)
* **`warning`** (Aliases: `caution`, `attention`)
* **`failure`** (Aliases: `fail`, `missing`)
* **`danger`** (Alias: `error`)
* **`bug`**
* **`example`**
* **`quote`** (Alias: `cite`)

#### Collapsible State Modifiers

- `???` = Collapsed by default (collapsible).
- `???+` = Expanded by default, but the user can still click to close it.
- `!!!` = Always open and cannot be closed (static block without any accordion toggle).
