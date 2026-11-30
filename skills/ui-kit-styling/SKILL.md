---
name: ui-kit-styling
description: Apply the Orcanos 6.0 UI Kit (Figma) to a project's UI — colors, Heebo typography, buttons, fields, status colors and the Orcanos logo — through the Figma MCP. Use when asked to style, restyle or theme an app "like Orcanos", "with the UI kit", "per the Figma kit", to add or update the Orcanos logo, or to check a UI against the Orcanos design system.
---

# Orcanos 6.0 UI Kit styling

The single source of truth is the Figma file **Orcanos 6.0 (UI Kit - More)**:
https://www.figma.com/design/BN34tIVKoBAmDwlufHsvh1/Orcanos-6.0--UI-Kit---More-?node-id=3394-18702

- fileKey: `BN34tIVKoBAmDwlufHsvh1`
- Kit page (documentation canvas): `3394:18702`

[tokens.css](tokens.css) holds the values already read from the kit. Start from it, and re-read Figma when
you need a component not covered there or suspect the kit changed.

## 1. Connect to Figma (standard MCP flow)

1. The Figma MCP is the claude.ai **Figma** connector. If its tools (`mcp__claude_ai_Figma__*`) are not
   listed, run a ToolSearch for `figma` — that reconnects a held sign-in. If it is still missing, tell the
   user to authorize Figma in their claude.ai connector settings and reload the session. Do not continue
   with guessed values.
2. Call `create_session` with fileKey `BN34tIVKoBAmDwlufHsvh1` and a one-line task description. Pass the
   returned `sessionId` on every later Figma call.
3. Before any `get_design_context` call, load the design-to-code guidance: the `/figma-design-to-code`
   skill if installed, otherwise read MCP resource `skill://figma/figma-design-to-code/SKILL.md`
   (server `claude.ai Figma`), and pass `skillNames: "resource:figma-design-to-code"`.

## 2. Where things are in the kit

Ask for these node IDs directly. **Sections return only sparse metadata**, so drill into the frames and
instances listed below. `get_metadata` on the whole page is ~430 KB; avoid it.

| Need | Node | Notes |
|---|---|---|
| Color palette | `3181:15873` | Brand, System, Routing State, Status, Shortcuts colors |
| Typography | `3181:15874` | Heebo; h1/h2, b1–b3, link1/link2 |
| Logo, colored (section) | `3271:15203` | Full logo instance `3179:14539` (132×18), small `3117:14293` (18×18) |
| Logo, white (section) | `3271:17380` | Full `3280:15481`, small `3280:15479` |
| Iconography | `3251:14940` | |
| Illustrations | `2997:16554` | |
| Buttons: Main / Secondary / Tertiary / AI | `3316:15828` / `3316:15829` / `3316:15830` / `3316:15831` | Main button instance `3254:16792`, Secondary `3316:7187` |
| Form fields (focus, error, passive, icons) | `2997:16557` | Focus field instance `3610:7527`; sub-sections `3610:7526` focus, `3318:16477` error, `3318:16282` passive |
| Modals & dialogs, dropdowns | `2997:16559` | Dropdowns `3438:17813` |
| Tooltips | `3569:11655` | |
| Spacing & sizing, Mobile | `3117:14272`, `3117:14273` | |
| Sidebars & menus | `3117:14278` | Collapsed `3569:11956`, expanded `3569:18302`, items `3569:19050` |
| Hover / transitions / micro-interactions | `3117:14280`, `3117:14281`, `3117:14282` | |

**Scale:** component specimens are drawn at **3×**. Divide sizes by 3 (the red measurement labels next to
each specimen give the real values). Example: the Main button renders 238×96 with 42px text, which is a
32px-tall button, 6px radius, 14px text, 21px icon, 4px gap, 5px/8px side padding.

`get_variable_defs` needs a selected layer in the Figma desktop app and fails otherwise; read colors from
`get_design_context` output ("These styles are contained in the design: …") instead.

## 3. Apply it to the project

1. Read the project's styling first (CSS variables, Tailwind config, theme file, component library). Map the
   kit onto the **existing** token names rather than adding a parallel system; add new tokens only for
   things the project lacks (e.g. `--action`, `--r-btn`).
2. Copy values from [tokens.css](tokens.css). Key decisions the kit makes:
   - Font **Heebo** (400/500/600/700). Headings Medium/Bold, not black (900).
   - Primary action button is **blue `#2F80ED`** (hover `#205EB1`, disabled = same blue at 32% opacity),
     not purple. Brand purple `#652AA5` / `#762FC4` is for brand, accents and the focused-field border.
   - Buttons: 6px radius, 32px tall. Fields: 4px radius, 1px `#DAD8E3` border, `#762FC4` on focus.
   - Status colors: Approved `#00C875`, In Process `#F77400`, In Work `#F6B000`, Cancel `#DF2F4A`,
     Draft `#E6E6E9`.
3. Accessibility: `#00C875` is too light for text on white (≈2:1). Use it for fills (pills, badges) and use
   the kit's darker green `#219653` for green **text**. Check other light status colors the same way.
4. Convert the Figma tool's React+Tailwind output to the project's stack; never install Tailwind for it.

## 4. Logo

- Download the SVGs from the URLs in the `get_design_context` result of the four logo nodes above with
  `curl -fsSL -o <file> <url>`. The URLs expire after 7 days; never reference them at runtime.
  Suggested names: `orcanos-logo.svg`, `orcanos-logo-white.svg`, `orcanos-logo-small.svg`,
  `orcanos-logo-small-white.svg`, in the project's static assets folder.
- Use the files unchanged. Don't recolor, redraw or override the SVG's root width/height; size with the
  `<img>` (or wrapper) keeping the 132:18 and 1:1 ratios.
- Colored logo on light surfaces; white logo on dark surfaces and in dark mode. Surfaces that stay white in
  dark mode (printed documents, white cards) keep the colored logo.
- Collapsed/narrow navigation uses the small round mark.
- For a self-contained HTML file (no server), embed the SVGs as `data:image/svg+xml;base64,…` URIs.

## 5. Verify

- Run the project's tests, then launch the app and look at the screens you changed: screenshot them
  (headless Chrome/Edge or Playwright) in light and, if supported, dark mode, and compare with the kit
  screenshots (`get_screenshot` on the relevant node).
- Report the deliberate deviations (e.g. darker green text) to the user.

## Windows gotchas seen before

- Files may use CRLF line endings; normalize before multi-line find/replace, and restore after.
- If PowerShell refuses `npm` ("running scripts is disabled"), use `npm.cmd`, or run
  `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.
