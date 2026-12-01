# Centralized Bilingual Help Hints for Every Screen

A brief for adding a small help icon to every screen, page, sub-page, section and
dialog of a web app. The hint shows two languages at once (for example Arabic
first, then English), whatever the UI language. All text lives in one registry
and one component renders it, so nothing is duplicated.

## Prompt

```
Add a help hint to every screen, page, sub-page, section and dialog of this app.
A hint is a small "?" icon next to the title. A tap or click shows what the
place is for, in <LANGUAGE A> first and then <LANGUAGE B>, both always shown.

Rules:
- One registry of texts, one component, one set of key builders. No key
  string or text is written twice. A missing key renders nothing; never show
  sample or fallback text.
- Keys come from stable identifiers (route name, doctype/schema name, report
  name, screen id, tab id, raw untranslated section label). Never from
  translated labels.
- Wire the hint into shared components first (page header, dialog shell, form
  section, sidebar title, settings tab strip); edit single pages only when
  they draw their own title.

Process:
1. Spawn two read-only explorer subagents in parallel:
   a) inventory every user-facing place (routes, sidebar, sub-pages, tabs,
      sections, dialogs) with the identifier available at render time and the
      file:line of its title;
   b) find the shared hook points, the house tooltip/popover component, how
      translation works (is a second language even in memory?), RTL handling,
      and the test setup.
2. Write a short design spec. Then have two fresh subagents review it without
   your conclusions: one for architecture (key stability, duplication, bundle
   size, keep-alive/portals, nested interactive elements), one for UX
   (touch vs hover, focus, screen readers, mixed-direction text, crowding).
   Fold in their findings.
3. Build the registry, component and wiring yourself. In parallel, give
   content subagents the key builders and exact identifiers and have each
   write one data file (pages/dialogs, record types/reports, settings
   screens/tabs, form sections). Share one text across schemas where a
   section means the same thing everywhere.
4. Tests: every entry has both languages (script check per language); every
   sidebar item, report, screen and tab has an entry; section keys stay
   stable when the UI is translated; a browser test that clicks the hint and
   sees both texts, also on a wide touch screen.
```

## Lessons

- Hover tooltips do not open on touch. Touch terminals and tablets are often
  wider than the "mobile" breakpoint. Use a click/tap popover on every device.
- Make the popover modal on touch-heavy screens (for example a point of sale),
  so the tap that closes it does not reach the control under it.
- Translated runtime labels (section titles) are not keys. Keep the raw label
  in a separate, untranslated field.
- Titles inside buttons or links (accordion headers, sidebar rows) need the
  hint as a sibling, never nested.
- Load the texts lazily (one shared dynamic import); they are large.
- In a dialog, put the hint after the first focusable control in the DOM, so
  initial focus or a barcode scanner's Enter never opens it.
- Give each icon a distinct accessible name ("Help: Sales Invoice"), and set
  `lang` and `dir` on each paragraph.
