# obsidian-snippets

CSS snippets to tweak the look of [Obsidian](https://obsidian.md/).

## Installation

Copy the `.css` files into your vault's `.obsidian/snippets/` folder, then enable
them under **Settings → Appearance → CSS snippets**.

## Snippets

### `obsidian-tree-icons.css`

Restyles the file-explorer sidebar:

- **Custom folder & file icons** — replaces Obsidian's default glyphs with clean
  Lucide-style open/closed folder and file icons, tinted with the text colour (or
  optionally the theme accent colour — see the commented variables at the top).
- **Windows Explorer-style tree lines** — draws vertical "trunk" + horizontal
  "elbow" connectors between nested items and hides the default collapse chevron.
- **Per-name icons** — overrides the icon for specific items by name. Supports
  exact-name matches (e.g. `Inbox` ⬇️, `Clippings` 📰, `Diary` 📆, `Work` 👨🏼‍💻,
  `Notes` 📝, `config` ⚙️, `Dashboard.md` 📋) and "ends-with" patterns that match at
  any depth (e.g. any `…Reference` 🗄️, `…archive` 🏛️, or `Tasks.md` ☑️).
- **Tunable** — icon size, spacing, colours and tree-line geometry are exposed as
  CSS variables at the top of the file; add your own rules by copying one of the
  name blocks (an accent-tinted Lucide-icon example is included, commented out).

![Folder & file icons with Explorer-style tree lines](obsidian-icons.png)

### `obsidian-hide-folders.css`

Hides folders from the explorer by name. As shipped it hides any folder whose path
contains `_resources` (the attachment folders created by the Local Images Plus
plugin) along with their contents, keeping the sidebar tidy. Edit the `_resources`
substring to target other folder names.
