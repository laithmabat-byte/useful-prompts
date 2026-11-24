# Prove a Restyle Leaves Print Output Unchanged

Use this brief when a UI restyle or theme change touches screens that print or export (browser print windows, PDF previews, iframe print sheets). A screenshot of the app proves only that the app looks right. This brief proves that the printed page did not change.

## Prompt

> You restyle the screens around a print preview. The printed page and the PDF must not change. Prove it with a before and after capture, not by reading the diff.
>
> 1. **Capture "before" first.** Before you edit anything, run the capture against the unchanged code (for example, your dev server on the base commit). Hot reload serves the new code after you edit, so you cannot get "before" back later without a second checkout.
> 2. **Catch the print document instead of opening a window.** In a Playwright init script, replace `window.open` with a stub. The stub records the URL and returns a fake window whose `document.write(html)` saves the HTML on `window`. Then click the real Print button. You now have one of these:
>    - the full HTML the app writes into the print window (client-built prints), or
>    - the URL the app opens (server-rendered prints).
> 3. **For in-page previews**, read the preview iframe's `srcdoc` and its `sandbox` attribute.
> 4. **Render each captured document by itself.** Open a new page on the same origin (so relative asset URLs load), call `setContent(html)`, wait for `document.fonts.ready`, and take a full-page screenshot at a fixed viewport.
> 5. **Remove the clock.** Before you take the screenshot, replace time stamps (for example `\b\d{2}:\d{2}:\d{2}\b`) in text nodes and in the saved HTML, so that two runs some seconds apart compare.
> 6. **Run in each app theme.** A print must look the same in a light and a dark app theme. Record the print document's own theme attribute and its computed body background and text colors.
> 7. **Compare.** Pixel-diff each before/after pair (PIL `ImageChops.difference(...).getbbox()`). Also diff the HTML. Split it into head and body: the body must be byte-identical. If the print copies the app CSS, a new utility class or icon that the restyle uses adds rules to the head. List those rules and show that the rendered pixels are still identical.
> 8. **Server-rendered output** (a PDF endpoint, a print view URL): show that the request URL and its parameters are unchanged. Then the server output cannot change because of a frontend edit.
> 9. **Report** each pair as "identical" or "N px differ in <box>", with an explanation for each difference. An element screenshot of the preview frame can differ at its border, because the border belongs to the app chrome, not the page.
>
> Keep the scripts and captures beside the screenshots, so a reviewer can run them again.

## Notes

- Use a test user that you own, and set its theme back to the default in a `finally` block.
- Inline styles in a report print table are often there because the PDF renderer gets no app CSS. Do not move them to classes during the restyle.
