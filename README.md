# axeptioSettings reference

A searchable reference of every key the Axeptio SDK accepts in `window.axeptioSettings`: type, default, accepted values, effect, code example and pitfalls.

Checked against the live `static.axept.io/sdk.js` (release 1.16.5) on 2026-12-07, plus the TCF SDK settings list and the Axeptio help center. Where the help center and the code disagree, the page follows the code and says so.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: styles, data and script in one file, no build step |
| `fonts/` | Figtree and Source Sans 3 (SIL Open Font License, licenses included) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Push these files to the root of a repository (or a `docs/` folder).
2. In the repository: **Settings → Pages → Build and deployment**, source **Deploy from a branch**, pick the branch and folder.
3. The site is live at `https://<user>.github.io/<repo>/` after a minute or two.

## Shareable links

Search and filters live in the URL, so links can be sent as is:

- `?q=iframe` search
- `?tags=geolocation,language&match=all` settings that have both tags
- `?source=sdk` undocumented keys only (`doc`, `sdk`, `internal`)
- `?sdk=tcf` keys the TCF SDK reads
- `#useDocumentLang` jump to one setting

Press `/` to focus the search box, `Esc` to clear it, `Enter` to jump to the first result.

## Editing a setting

All content is in the `SETTINGS` array near the bottom of `index.html`. Each entry has:

- `key`, `status` (`doc`, `sdk`, `internal`), `tcf` (`true`, `false` or `'only'`)
- `type`, `def` (SDK default), `gtm` (how to set it in the GTM template)
- `tags` (keys of the `TAGS` object), `summary`, `values` (`[value, effect]` pairs)
- `body`, `warn`, `danger`, `info` (HTML), `example` (code), `illus` and `illusCap` (the "Effect" illustration), `see` (related keys)

When a new SDK release ships, update `SDK_RELEASE` and `CHECKED` at the top of the data block after re-checking the settings class in `sdk.js`.
