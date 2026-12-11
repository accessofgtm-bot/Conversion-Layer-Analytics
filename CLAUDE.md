# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The marketing site for ConversionLayer Analytics, a GA4 / GTM / server-side tracking consultancy. The whole repo is one file, `index.html` (~650 KB). It is a **self-unpacking bundle** exported from a design tool. It is not hand-written HTML. There is no build system, package manager, linter, test suite or git history.

To preview it, open `index.html` in a browser. It needs JavaScript and `DecompressionStream`, so use a modern browser. It works from `file://`.

## How the bundle works

The visible `index.html` holds only a loader `<script>` and four data islands:

- `<script type="__bundler/manifest">`: JSON map of `uuid -> {mime, compressed, data}`. `data` is base64, and gzip-compressed when `compressed: true`. It holds:
  - `1f47a491-…`: the **dc-runtime**, which provides the `<x-dc>` / `DCLogic` component system. It is generated code, marked "do not edit".
  - `9c9daeb7-…`: the lucide icon library.
  - React 18.3.1 and ReactDOM. These are mapped to their unpkg URLs through `__bundler/ext_resources`.
  - IBM Plex Mono and other fonts as woff2. They become `data:` URLs.
- `<script type="__bundler/template">`: **the actual page**, stored as one JSON-encoded HTML string. Asset uuids appear in it as `src`/`url()` values. The loader replaces them with blob/data URLs, parses the template, swaps it in for the document and re-runs its scripts.
- `__bundler/ext_resources` and `__bundler/page_order`: the second is `[]`, because there are no nested pages.

Almost all content and logic changes belong in the **template**.

### Editing the template

You can't edit the page text directly in `index.html`: it sits inside a JSON string. Decode it, edit it, then re-encode it in exactly the same way. This round-trip has been checked to reproduce the file byte-for-byte:

```python
import json, re
p = 'index.html'
s = open(p).read()
m = re.search(r'(<script type="__bundler/template">\n)(.*?)(\n  </script>)', s, re.S)
tpl = json.loads(m.group(2))
# ... modify tpl (plain HTML string) ...
enc = json.dumps(tpl, ensure_ascii=False).replace('</', '<\\u002F')
s = s[:m.start(2)] + enc + s[m.end(2):]
open(p, 'w').write(s)
```

Keep `ensure_ascii=False`, because the template contains non-ASCII characters such as `—` and `·`. Keep the `</` → `</` escaping, so the outer `<script>` doesn't end early. For larger edits, write the template to a scratch file, edit it there, and then re-embed it.

## Template structure

- `<x-dc>` wraps everything. A `<helmet>` block holds `<title>`, meta/OG/Twitter tags, the canonical URL, and JSON-LD `ProfessionalService` schema.
- The markup is a single-page layout, written as dc-runtime templates with `{{ binding }}` placeholders (about 200 of them). Sections, in order: `#top` (hero), `#architecture`, `#problems`, `#services`, `#expertise`, `#industries`, `#process`, `#quality`, `#work`, `#portfolio`, `#about`, `#engagement`, `#cta`, `#contact`, then the footer.
- All styling is **inline `style` attributes**. There are no CSS classes for layout. The palette is dark navy (`#060A13`, `#080D18`, borders `#111A2D`), with accents `#2F6FEB` (blue), `#5FE3CB` (teal) and `#F4B544` (amber).
- The logic lives in one `<script type="text/x-dc" data-dc-script data-props=…>` near the end of the template. It defines `class Component extends DCLogic`, which is React-style: `state`, `setState`, refs, `componentDidMount`. A large method at the end returns the object that supplies every `{{ binding }}`. Section data comes from arrays built in that method: `problems`, `services`, `industries`, `steps`, `caseTabs`, `brands`, `engagements` and others. To change list content, edit those arrays, not the markup.
- `data-props` declares editor-exposed props: `motionLevel` (Full/Reduced), `showStoryRail` and `showEventStream`.

## Pre-launch configuration

`Component.CONFIG` at the top of the `x-dc` script:

- `CONTACT_EMAIL`, `LINKEDIN_URL` (still the placeholder `your-profile`), and `PRIVACY_URL` (`/privacy`; no such page exists in this repo).
- `BOOKING_URL`: if empty, the "Book" buttons scroll to `#contact`. An `http(s)` URL opens in a new tab.
- `FORM_ENDPOINT`: if set, the contact form sends a JSON POST with `{ name, email, company, website, projectType, platforms, description, timeline }`. If empty, the form falls back to a pre-filled `mailto:`.

The domain `https://conversionlayeranalytics.com` is hard-coded in several places in `<helmet>`: canonical, `og:url`, `og:image`, and the JSON-LD `url`/`email`/`sameAs`. These must stay consistent with `CONFIG`. `og-image.png` is referenced, but it isn't in the repo.

The site has no real analytics tags installed. The `dataLayer` strings in the template are illustrative copy for the hero and architecture animations.
