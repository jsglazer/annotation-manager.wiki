# Annotation Manager

Annotate text inline in Obsidian, view annotations for the current note in a sidebar, style them with custom colors, attach freeform tagged comments, and query annotations with Dataview.

---

## Features

| Feature                  | Summary                                                                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Inline annotations**   | Wrap any text in `{={Identifier}your note=}` to tag it                                               |
| **Identifier**           | Can be parent or parent/child (e.g., math or math/calc)                                              |
| **Live Preview**         | Delimiters are hidden; only the annotated text is shown, optionally styled                           |
| **Annotations sidebar**  | Annotations in the current note, grouped by identifier, with one-click navigation to jump to any entry |
| **Comments**             | Freeform tagged notes (`{@your comment@}`), independent of annotations, with their own sidebar        |
| **Custom styling**       | Assign font color, background color, and font size per identifier or wildcard                        |
| **Dataview integration** | Annotations exposed as a `cc` field on every note's page object                                      |
| **Config file**          | Define identifier styles in a Markdown table; open the file in Reading Mode for inline color pickers |

---

## Quick Start

1. Install **Annotation Manager** from the Obsidian community plugins browser.
2. Write an annotation anywhere in a note:
   ```
   The result {={note}converges in O(n log n)=} for all inputs.
   ```
3. Add a comment with the **Add comment** command, or type `{@your comment@}` directly.
4. Open the sidebars via the ribbon icon or the **Show annotations sidebar** / **Show comments sidebar** commands.
   1. The sidebar toggle-button panel (`SB`, `A-F`, `B-V`, `B-F`, `C-V`, `C-F`) lets you switch sidebars and flip visibility/formatting without leaving the pane.
5. To add styling, go to **Settings → Annotation Manager → Add Identifier** or manage identifier styles in a standard Obsidian note that you specify in the plugin settings.

> 📷 **Screenshot placeholder:** a note with styled annotations and comments in Live Preview, both sidebars open side by side.

---

## Notes

- Tested with the built-in and Minimal themes only.
- Annotations and comments are parsed from raw Markdown and work in both Live Preview and Source Mode.
- The `{=`/`=}` and `{@`/`@}` delimiters are visible in Source Mode; they are hidden in Live Preview and Reading View.
- Avoid `=}` inside annotation text, or `@}` inside comment text — the parser truncates at the first one it finds.
- Do not place annotations or comments inside inline code or fenced code blocks.

---

## Wiki Pages

- **[[Annotations]]** — syntax, styling, sidebar, commands
- **[[Comments]]** — syntax, tag inheritance, sidebar, commands
- **[[Configuration]]** — all settings, config file setup, and reading-mode color pickers
- **[[DataviewJS Examples]]** — querying annotations with Dataview

---

*Written by Claude!*
