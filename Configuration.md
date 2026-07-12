# Configuration

This page covers every setting for Annotation Manager. Settings are organized into three tabs: **General**, **Annotations**, and **Comments**.

---

## Initial setup

1. Install **Annotation Manager** from the Obsidian community plugins browser and enable it.
2. Open **Settings → Annotation Manager**.
3. Add identifiers and their colors under the **Annotations** tab (see [Identifier styles](#identifier-styles) below).
4. A link to this wiki is on the **General** tab if you need to come back to it.

There is no separate config file — the settings panels are the only way to create or edit identifiers. (Older versions supported a Markdown config-file source; that option was removed, and any settings saved by an older version are migrated automatically the first time the plugin loads.)

---

## Identifier styles

An **identifier** is the label inside `{={identifier}text=}`. You can assign colors and a font size to any identifier. Comments reuse the same identifier styles when tagged.

Identifiers can be flat (`note`) or hierarchical (`math/hot`). A wildcard (`math/*`) matches every `math/child` annotation that does not have its own specific style — specific identifiers always take precedence over wildcards.

### Annotations & Associated Comments grid

Open **Settings → Annotation Manager → Annotations**. The **Annotations & Associated Comments** grid lists every configured identifier with these columns:

| Column | What it does |
| --- | --- |
| **Use** | Enable/disable this row without deleting it. Unchecked rows are skipped, so an exact identifier match falls back to a wildcard as if the row didn't exist. |
| **ID** | The identifier name (`math/hot`, `math/*`, `stats`, …). |
| **Light: Brk Fr/Bg, Text Fr/Bg** | Bracket and text colors used in the light theme. Each of the four swatches (bracket foreground, bracket background, text foreground, text background) has its own checkbox — click the swatch to open the color picker, or type a hex code; picking a color auto-enables its checkbox. |
| **Dark: Brk Fr/Bg, Text Fr/Bg** | The same four swatches for the dark theme. |
| **Size** | Font size as any CSS value (`14px`, `1.2em`, `0.9rem`, `large`, …), or blank to inherit. |
| **Example** | A live preview of the identifier's current styling, updated as you change colors or size. |
| **Del** | Deletes the row after a confirmation prompt (this cannot be undone). |

To add a new identifier, use the **Add identifier** field below the grid — type a name (e.g. `math/hot` or `stats`) and click **Add**. Changes apply immediately to all open editors.

---

## Comments settings

Open **Settings → Annotation Manager → Comments**.

| Setting | Description |
| --- | --- |
| **Hide brackets** | Hide the `{@` and `@}` delimiters in Live Preview |
| **Bracket formatting** | Apply the comment's tag color to the bracket portion |
| **Hide comments** | Hide the entire comment — brackets and text — in Live Preview |
| **Comments formatting** | Apply the comment's tag color to the comment text |
| **Auto-inherit adjacent tag** | When the **Add comment** command runs immediately after an annotation (no space), skip the identifier picker and inherit that annotation's tag instead of prompting |

### Comments (unassociated) grid

Below the toggles, the **Comments (unassociated)** grid sets bracket and text colors (foreground/background, each with its own enable checkbox) for **light** and **dark** themes, independent of any tag color:

- **Brk** — colors the `{@`/`@}` characters themselves when brackets are shown.
- **Text** — colors comment text when no tag color resolves (untagged comments, or comments not immediately adjacent to an annotation). This is what makes **Comments formatting** visibly do something even for untagged comments.

A live **Example** column shows the current styling.

See [[Comments]] for the full syntax and tag-inheritance rules.

---

## General tab

Open **Settings → Annotation Manager → General**.

The General tab has links to this wiki and to the GitHub Issues page, plus two color grids that used to live on a separate Sidebar tab:

| Section | What it controls |
| --- | --- |
| **Sidebar Format Options** | Colors for the sidebar toggle buttons (`A-F`, `B-V`, `B-F`, `C-V`, `C-F`), separately for **On** and **Off** states and for light/dark themes. Each swatch has its own enable checkbox, plus a live **Example** column. When the current note has no annotations or comments, every button (including `SB`) turns a fixed grey instead of using these colors, to signal there's nothing to toggle. |
| **SB flash colors** | The color briefly flashed on the `SB` button when clicked, before it switches between the Annotations and Comments sidebars — separate values for light and dark themes. |

---

## Toggle commands

The following commands are available from the command palette (prefix: *Annotation Manager:*):

| Command | What it does |
| --- | --- |
| **Show annotations sidebar** | Toggle the annotations sidebar open/closed |
| **Show comments sidebar** | Toggle the comments sidebar open/closed |
| **Apply identifier to selection** | Wrap selected text with a chosen identifier, or insert a blank annotation at the cursor |
| **Apply last identifier to selection** | Re-apply the most recently used identifier |
| **Add comment** | Insert a freeform comment, prompting for a tag (or inheriting one — see [[Comments]]) |
| **Comment & annotate** | Wrap the current selection as an annotation and insert an empty adjacent comment sharing the same tag, in one step |
| **Toggle bracket/identifier visibility** | Show or hide `{={id}` and `=}` delimiters in Live Preview and Reading View |
| **Toggle bracket/identifier formatting** | Enable or disable custom colors on the bracket/identifier portion |
| **Toggle text formatting** | Enable or disable custom colors on annotation text |
| **Toggle comment bracket visibility** | Show or hide `{@` and `@}` delimiters in Live Preview |
| **Toggle comment bracket formatting** | Enable or disable the tag color on the comment bracket portion |
| **Toggle comment text visibility** | Show or hide the entire comment |
| **Toggle comment text formatting** | Enable or disable the tag color on comment text |
