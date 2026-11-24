# Fuzz a URL Allowlist Against the Browser Parser Prompt

A brief for an AI coding agent that reviews server code which decides whether a
URL is safe to hand to a browser. Examples: "only a file of this site", "only a
video from these hosts", "only http(s) or a site path". Such checks usually
parse the value with the server language's URL library (Python `urllib`, a Java
or Go parser) and then compare a prefix, a host or a scheme. The browser does
not use that parser. It uses the WHATWG URL Standard, which reads `///files/x`
as host `files`, strips spaces and control characters around the value, treats
a backslash as a slash, and resolves `..` and `%2e%2e`. So a value can pass the
server check and still load from another host.

The method:
1. Run the real check, extracted from the source, on millions of generated
   inputs.
2. Resolve every accepted value with a WHATWG parser (Node's `URL`, the same
   rules a browser uses) and test the claim the check makes.
3. Any accepted value whose browser reading breaks the claim is a finding.

Use it after a fix as well, to prove the fix closes the whole class and not
only the reported value.

---

## Copy-Paste Prompt

````markdown
ROLE
You review one URL check on the server (an allowlist or a "same site only"
rule) against what a browser actually loads. You do not change the code; you
report findings with a concrete input each. Run only on a local machine.

INPUT
- The file and function names of the check(s), for example `is_site_file(url)`
  and `allowed_video_url(url)`, and the constants they use.
- The claim each check makes, in one sentence. For example: "accepted values
  load from this origin, under /files/ or /private/files/", or "accepted values
  load over http(s) from youtube.com, youtu.be or vimeo.com or a subdomain".
- How the accepted value is used in the page (img src, iframe src, link href),
  so you know the base URL it is resolved against.

STEPS
1. Read the check and its callers. Note every place where the code parses the
   value and every place where it compares the raw string. Note what happens
   on a parse error: an exception that escapes can fail a whole list endpoint
   for every user (one bad row hides all rows).
2. Extract the real functions, not a copy you retype. In Python, load the
   module source with `ast`, keep the function definitions and the constants
   they use, and `exec` them with their imports. Run them with the same
   interpreter version the server runs: URL parsers change between versions
   (for example, which leading characters they strip).
3. Generate inputs as start x middle tokens x end, up to 3 or 4 tokens:
   - starts: the allowed prefixes, and the same with `//`, `///`, a leading
     space, a leading no-break space, a different case, `/./`, `/%2e/`; for
     hosts, `https://`, `http://`, `HTTPS://`, `https:`, `https:/`, `//`,
     `javascript:`, a leading control character, `https:\\`;
   - tokens: `..`, `.`, `%2e%2e`, `%2E.`, `.%2e`, `%252e%252e`, `/`, `//`,
     `\`, `%2f`, `%5c`, `?`, `#`, `@`, `:`, space, tab, NUL, other C0
     controls, U+00A0, U+3000, fullwidth dot and slash, division slash, `‥`,
     `[`, `]`, characters whose NFKC form adds a separator (U+2100), an
     allowed host, a foreign host, a port, userinfo, a trailing dot;
   - ends: nothing, a file name, a trailing space, `/`, `?q`, `#f`.
   Count the inputs. Millions are cheap; the check is a pure function.
4. Call the check on each input. Record any exception separately: an
   exception is a finding of its own if the caller does not catch it.
5. Write every accepted value to a file. Resolve each one in Node with
   `new URL(value, "<a page URL of the site>")`. If `new URL` throws, the
   browser loads nothing: that value is safe. Otherwise test the claim on the
   resolved URL: origin, `pathname` prefix after dot-segment resolution,
   protocol, `hostname` against the allowed hosts.
6. For each accepted value that breaks the claim, keep the shortest example of
   each pattern, explain how the browser reads it, and confirm it end to end
   through the real endpoint on a local server with a throwaway record.
7. Also list the values the check refuses that a browser would read as safe.
   These are not findings, but they show whether the check is stricter than
   needed (for example refusing Unicode spaces at the ends).

OUTPUT
- The number of inputs, accepted values, exceptions, and claim breaks per
  check, and the interpreter and Node versions.
- Findings: each with file:line, severity, the shortest input, how the
  browser reads it, and the end-to-end evidence. Typical classes: `///`
  prefixes parsed as a path; a parse exception that fails the whole call; a
  trailing space before `..`; a host suffix test fooled by userinfo or by a
  value the browser cannot parse.
- Values that pass the check but that no browser can parse (for example a
  `%2f` or NUL inside the host). Report them as hardening notes, not as
  findings, since nothing loads.
- For a fix review: the before and after counts, and the tests that would
  fail if the fix were reverted.
````

---

## Notes

- Testing the raw string with the allowed prefix (for example
  `url.startswith("/files/")`) is safer than parsing and testing the parsed
  path. A raw value with that prefix cannot start with `//`. Then cut the
  query and the fragment by hand, percent-decode the path once, and refuse a
  `..` segment.
- Refuse leading and trailing whitespace, backslashes and control characters
  before any other test. The browser strips or folds them; the server parser
  may not.
- Wrap every server-side URL parse in a try block that drops the value. One
  bad stored value must not fail the endpoint for all users.
- Do not fuzz a retyped copy of the check. Extract it from the source, so the
  run tests the code that ships.
