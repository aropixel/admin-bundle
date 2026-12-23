# CLAUDE.md — AdminBundle

> **IMPORTANT — maintenance safeguard**
> This file documents implicit contracts that are not apparent from reading the code.
> **Any change to an invariant listed here must be reflected here immediately.**
> A stale CLAUDE.md is actively misleading — better to delete it than let it lie.

## Documentation

- [Index](doc/index.md)
- [Installation](doc/installation.md)
- [Entities — extension and MappedSuperclass](doc/entities.md)
- [Forms](doc/forms.md)
- [Single image (`ImageType`, `aropixel:make:image`)](doc/image.md)
- [Image gallery (`GalleryType`)](doc/gallery.md)
- [DataTable](doc/datatable.md)
- [CRUD generator (`aropixel:make:crud`)](doc/make_crud.md)
- [User management](doc/create_user.md)
- [i18n](doc/i18n.md)
- [Twig macros](doc/macros.md)
- [Theming — the `--aro-*` token API](doc/theming.md)
- [Icons — ux-icons / Lucide, and overriding](doc/icons.md)
- [Form theme block reference](doc/form-theme-blocks.md)
- [Upgrading to v3](doc/upgrade-v3.md)
- Component catalogue — live at `/admin/_catalog` (dev only)

---

## Component catalogue — keep the static export in sync

The catalogue exists in **two forms**, and they must not drift:

- **Live** — `catalog/index.html.twig` at `/admin/_catalog` (dev only). Rendered on the real
  CSS, it cannot lie about how the admin looks.
- **Static** — `docs/catalog.html` (+ `docs/index.html`), a self-contained export published
  via GitHub Pages, with `doc/assets/catalog-preview.png` as the README hero. It embeds a
  **frozen copy** of the bundle CSS.

> **Whenever a component's CSS changes, rebuild the static export.** Run `castor catalog:build`
> from the repo root (rebuilds the embedded CSS from source and re-shoots the preview;
> `--no-shot` skips the screenshot and needs no running app). Skip this and the published
> catalogue shows the *old* admin — the whole point of the export is defeated. Adding a *new*
> component also means editing the markup of **both** `catalog/index.html.twig` and
> `docs/catalog.html` by hand, then rebuilding.

> **Never hand-edit `docs/catalog.html`'s first `<style>` block** — it is generated. A missing
> `}` there is invisible in the live admin (each `@import`ed file auto-closes at its own EOF)
> but in the single concatenated export it nests every following rule, silently disabling
> whole components. The `qa:css` `brace_imbalance` check catches this at the source.

---

## Non-obvious invariants

### Security pages take the configured logo
`Security/`, `Reset/`, `First/` and `Activation/` templates render `asset(admin_theme.logo.path)`, never a
hard-coded `bundles/aropixeladmin/img/logo.png` (the default value of that option): a consumer that sets
its own logo must see it on every unauthenticated page too. Every view a status controller maps
(`Reset\RequestStatusAction`, `Reset\AccountStatusAction`, `Activation\RequestStatusAction`) must exist —
a missing one is a 500 on a real path (an expired link).

### Bootstrap lives in `@layer bootstrap` — and `!important` reverses that

- For **normal** declarations, unlayered CSS (ours, and an integrator's) beats layered
  Bootstrap. That is the whole point of `css/foundations/_bootstrap-layer.css`.
- For **`!important`** declarations the layer order is reversed (CSS Cascading 5 §6.4): a
  layered important declaration beats an unlayered one. **Every Bootstrap utility is
  `!important`**, so a `.w-100` in the markup silently defeats an unlayered
  `.my-column { width: 350px !important }`. There is nothing to escalate to — the fix is to
  drop the utility from the markup.
- This is the real reason `components/` may not use `!important`: ours would lose too.
- Integrators upgrading to v3 must audit every `!important` of theirs sitting on an element
  that also carries a Bootstrap utility for the same property. The relation flipped.

### `User` entity (MappedSuperclass)

- `User` is `#[ORM\MappedSuperclass]` — instantiate directly with `new User()`, never via a factory.
- **Never use `UserRepository::create()` in fixtures.** `create()` calls `PasswordInitializer`, overwrites the plain password, and forces `enabled = true` when a plain password is present. In fixtures, use `new User()` + `setPassword($hasher->hashPassword(...))` directly.
- `getRoles()` **always appends `ROLE_ADMIN`** even when the roles array is empty. Passing `ROLE_SUPER_ADMIN` to `setRoles()` alone is not enough — use `setSuperAdmin(true)`.

### `PublishableTrait` + `Publishable`

- The trait provides the logic (`isPublished()`, `isScheduled()`, etc.) but **not the `$status` property** — it must be declared on the concrete class.
- The constants `STATUS_ONLINE` / `STATUS_OFFLINE` live on `Publishable`, not on the trait.
- `isPublished()` uses `property_exists($this, 'publishAt')` — scheduling is only active when these properties exist on the concrete class.

### `AttachedImage` (MappedSuperclass)

- `AttachedImage` is `#[ORM\MappedSuperclass]` — the concrete application class must be `#[ORM\Entity]` and add the inverse relation (`OneToOne` or `ManyToOne` back to the parent entity).
- `setImage()` saves `$oldImage` internally to detect changes — never call `setOldImage()` manually.

### Gedmo (common to all entities)

- **Never call `setSlug()`** — Gedmo generates it on `flush()`. The setter exists but manually overriding it breaks consistency.
- **Never set `createdAt` / `updatedAt`** — Gedmo Timestampable manages them.

### `aropixel:make:crud`

- Backslashes in the FQCN argument are stripped by the Docker shell (`/bin/bash -c`). Always wrap in single quotes: `'App\Entity\Project'`. The command handles this via `extractShortName()`, but the controller name may be wrong if the regex does not match.
- Generated templates are placed in `templates/admin/{entity_snake_case}/` (e.g. `Project` → `admin/project/`).

### `EditorType` (QuillJS)

- The stored HTML and the DOM Quill manipulates are **not the same markup**. Quill 2 puts every list in an `<ol>` with `data-list` on the `<li>`, and injects `<span class="ql-ui">` nodes. `toEditorHtml()` / `toStorageHtml()` in `js/module/quill/quill-editor.js` translate both ways — **never** write `quill.root.innerHTML` straight to the textarea, it leaks the interface nodes into the database.
- `Shift + Enter` relies on a `softbreak` blot registered on tagName `BR`, which overrides the tagName lookup for Quill's own `Break`. Quill still creates its empty-line breaks by blot name, so both coexist — but registering another `BR` blot would break soft line breaks.
- The clean-paste matcher only runs on a real paste, never on load: initial content is assigned through `innerHTML`, which bypasses the clipboard matchers. Loading through `clipboard.convert()` instead would strip colours and sizes from saved content.
- The `file` toolbar handler **must** be passed to the `Quill` constructor. `file` is not a Quill format, so a button whose handler is registered later with `addHandler()` never gets a listener. `image` is a known format and may keep being overridden after construction.
- The `link` format is overridden (`AroLink`) so its value can be `{ href, target }` — the « Nouvel onglet » checkbox in the tooltip drives `target`. The snow tooltip's `save()` is replaced per instance for link mode; the theme's own preview keeps using the *original* `Link.formats()` (string), which is why `AroLink.formats()` returning an object does not break it.
- **HTML Quill has no format for is preserved** by `js/module/quill/html-preservation.js`: `prepareHtml()` marks it on load (class `aro-html-block` → container blot, `aro-html-inline` → inline blot, `<aro-embed data-aro-html="…">` → atom kept byte for byte, `<aro-line>` → text written straight into a container) and `restoreHtml()` removes every marker on save. The marking relies on Parchment looking blots up **by class before tag**; the blots' own `tagName`s are custom (`ARO-BLOCK`…) so that they never claim *unmarked* `<div>`s. Any new native format must be added to the `NATIVE_*` lists there, or its elements get preserved as unknown.
- `toStorageHtml(toEditorHtml(x))` must equal `x` (modulo browser normalisation). `tests/js` checks it for a corpus, after a typed character, through the source view and through undo: run `npm install && npm test` in `tests/js` (Node 22). Add a corpus entry for any HTML a project reports as lost.
- Loading **never writes the textarea**: it is only updated on `text-change`. A form saved untouched keeps the stored HTML byte for byte — the guarantee against silent loss.
- The `history` module is replaced (`AroHistory`) by HTML snapshots: Quill's own replays deltas, which carry neither preserved containers nor unmodelled attributes, so undoing a deletion would bring back bare text.
- `Inline.compare` is patched so the preserved inline blot is never reordered against bold/italic/link, and `Scroll.deleteAt` so that joining two lines keeps the one whose removal would empty a preserved container.
- Previews of atoms are `inert` and their form controls `disabled` (they live inside the admin `<form>`: they would be posted, or submit it). Clicks on preserved `<button>`s are cancelled for the same reason.
- The `<>` button opens an **editable** source panel that replaces the `.ql-container` (class `quill-source-mode` on the container). The panel's textarea holds *storage* HTML pretty-printed by `prettyHtml()`; `compactHtml()` strips that indentation before the HTML reaches the textarea field or `quill.root.innerHTML` — skipping it would leak literal newlines into the rendered content (`white-space: pre-wrap`). It also runs on the stored value when the editor loads: CKEditor content carries newlines between blocks and after every `<br>` (`line<br>\nline`), which the editor would otherwise show as empty paragraphs or doubled line breaks. Newlines next to a `<br>` or a block edge are dropped, other newlines become a space, `<pre>` is untouched.

- An empty editor is **not** empty for Quill: it always keeps one line, rendered `<p><br></p>` (or `<h2><br></h2>`, `<p class="ql-align-center"><br></p>`… after a line format). Stored as is, it makes a field the user left blank look filled, and the site renders an empty block. Both ends normalise it to an empty string: `isBlankHtml()` in `toStorageHtml()` on the browser side, `EditorType::isBlank()` in a `PRE_SUBMIT` listener on the server side (for submissions that skip the JS). "Blank" means no text (non-breaking and zero-width spaces included) and no content element (`img`, `iframe`, `video`, `audio`, `object`, `embed`, `hr`, `table`) — keep both lists in sync.

### `DataTable`

- Columns are defined inside the `index()` action of the controller, not in a constructor.
- `searchIn()` takes Doctrine property names, not SQL column names.
- The response is an extended `Response` — do not re-wrap it in a `JsonResponse`.
