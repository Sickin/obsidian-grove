# Grove

Grove is an Obsidian theme with a graphite folder pane, quiet toolbars and tags that stay visible when you collapse Properties. Requires Obsidian 1.13.0 or newer.

## Install

**BRAT** — In [BRAT](https://github.com/TfTHacker/obsidian42-brat), choose **Add a beta theme** and enter `Sickin/obsidian-grove`. Select **Grove** in Settings → Appearance. BRAT tracks updates from the default branch. No GitHub token is required.

**Manual installation** — Download `theme.css` and `manifest.json` from the [latest release](https://github.com/Sickin/obsidian-grove/releases/latest). Place both in `.obsidian/themes/Grove/` and choose Grove in Appearance. Replace both files together when updating manually.

## Setup

The desktop design uses an 18 px editor font, readable line length, inline titles and Notebook Navigator in dual-pane mode. Avenir Next falls back to the system font.

Set Properties in document to Visible. Click Properties to fold or expand the other fields.
Grove promotes the native lowercase `tags` property above the disclosure in Live Preview and Reading view. It does not collect hashtags from body text or change YAML. Obsidian controls the fold state. Source mode keeps raw YAML.

Style Settings → Grove controls accent colors, readable width, line height, tags placement, checkbox shape, link underlines, folder background and navigation counts. Page View is unnecessary.

## Desktop smoke test

Open Grove sample.md in a vault. Confirm three pills appear once under the title. Fold Properties and switch views with Cmd/Ctrl+E. The tags should stay visible while status, departure and location disappear. Reopen Properties and verify those fields return. Toggle Keep tags inside Properties to restore the standard row. Check both color schemes with a selected folder and note, then restore the original scheme.

## Grove 0.2

Style Settings adds Compact heading spacing, Minimal toolbar, Hide status bar, Heading level indicators and Compact note previews. These default to on. Level labels appear in desktop note panes at least 800px wide on screens at least 900px wide. Switch off Hide status bar to see sync and word counts.

### Suggested sidebar layout

These are optional Notebook Navigator 3.6.2 preferences. They persist if you switch themes.

- Navigation pane → Item height → 34px.
- File display → Show note preview → 2 rows. Turn off Show file icons, Show feature image, Show file tags and Task progress.
- Display filters → Hide files in the current profile → append `*.png, *.jpg, *.jpeg, *.gif, *.webp, *.svg, *.bmp, *.avif, *.heic`. This affects the navigator list and counts. Embedded images still render.
- Drag the left sidebar divider to about 510px total for a 200px folder tree and a 310px list.

Grove styles the title and caps preview text at two lines. Set the row count in Navigator to match because Navigator measures the rows. No changes to plugin code are needed.

## Grove 0.3

In Style Settings → Grove, Note font size follows Obsidian’s Appearance preference by default. Choose a pixel size to override it in Markdown panes. Reset to Follow Obsidian for the native size. Minimal toolbar also simplifies tabs. Show backlinks below notes restores the embedded section if the core Backlinks option is on.

In a desktop side-by-side layout the vault switcher uses the folder column as its CSS sizing anchor. Match vault footer to the note list restores Obsidian’s full-width footer. For tighter spacing, set Navigator’s Navigation pane → Root item spacing to 4px. File dates retain the plugin’s native layout.

Grove includes Calendar Notes and Claudian styling for the right sidebar. To use only those styles in another vault, copy grove-sidebars.css to .obsidian/snippets and enable it under Appearance → CSS snippets. Use either the full theme or the standalone snippet in a vault to avoid duplicate controls.

## Grove 0.4

In Style Settings → Grove · Sidebars, adjust calendar title size (15px), event tint (6%), Claudian message size (16px), line height (1.6) and paragraph spacing (13px). These defaults also work without Style Settings. Short timeline events cap title size at 15px. Longer events with enough height can wrap to two lines. Meeting times and the calendar range remain controlled by Calendar Notes.

The standalone snippet adds Grove · Notes and workspace. Note font size follows Obsidian by default. Turn on Show status bar to restore desktop sync, status and count controls. The full theme keeps the original Grove note size and Hide status bar controls.

The shared CSS begins with the Grove · Sidebars settings block in both files. Keep that suffix identical. Only the snippet needs the standalone workspace controls.

## Grove 0.5

In Style Settings → Grove, adjust Note title, H1, H2 and H3 sizes separately (35, 29, 23 and 19px). Each scales up if the body font would flatten the hierarchy. Note font size still follows Appearance unless overridden. Default line height is 1.65.

Minimal toolbar reveals secondary note actions on hover or keyboard focus. Fade inactive note tabs is optional. Match top strip to the note list and Match vault footer to the note list restore the corresponding full-width light surfaces in light mode.

On desktop, the graphite strip and vault footer follow the width of the folder pane in side-by-side Notebook Navigator layouts. The theme leaves file ordering, dates, virtual row heights and the calendar toggle to Navigator. Check both edges after resizing the folder column, with the calendar visible and hidden.
