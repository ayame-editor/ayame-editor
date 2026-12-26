# Changelog

All notable changes to Ayame Editor are tracked here.

## v0.10.4-alpha.1 - 2026-12-26

- Updated `cookie` and Vite to clear security advisories.

## v0.10.3 - 2026-11-22

- Restored syntax highlighting. An active analysis rule or Find query used to
  replace the syntax pass for the whole viewport, and the built-in analysis
  profile meant a rule was always active, so syntax colours never rendered.
  Each row now composes its syntax tokens, analysis marks, and Find marks in
  one nested pass (`row-layers.ts`, `editor.ts`), outermost to innermost, so a
  range spanning several tokens stays one background and the active Find match
  remains the strongest signal.
- Stopped Find marks from shifting the text after them. Every match pushed the
  remainder of the line right by the mark's border, so a row with five matches
  drifted by more than a character; the mark no longer changes the glyph
  advance.
- Search and replace failures now carry the server's reason, including the
  restart-required answer after an update, instead of a bare "search error".
  Repeated failures of the same operation collapse into one notification.
- A pattern the browser accepts but the engine's regex dialect rejects
  (look-around, backreferences) is now compiled on the server before the worker
  starts (`validate_search`), and before a folder grep walks its tree. The
  notification names the construct instead of reporting "worker process
  failed", and folder grep no longer treats the pattern as a silent empty
  result.
- Theme `type` now drives the native `color-scheme`, so dark themes get dark
  checkboxes, scrollbars, and form controls; custom themes get the same
  treatment from their settings, and the accent colour is declared once.
- Go to Line accepts `line:column`, a percentage (`50%`), and signed offsets
  from the caret (`+20` / `-20`), and folds full-width digits and punctuation
  typed with a Japanese IME left on. An entry that names no position is
  reported instead of jumping to whatever digits it contains.
- The status bar reports the selected line and character counts beside the
  caret position. A selection that reaches past the loaded viewport reports the
  line count only, without fetching on every caret move.
- Split `serve/ops.rs` (1,551 lines) into `registry`, `worker`, `artifact`, and
  `query` modules behind a small module root. Behaviour is unchanged; the
  worker supervision, endpoint bodies, and their tests now live with the part
  they cover.

## v0.10.2 - 2026-10-24

- Update the reviewed dependencies and retain the recorded security compatibility fixes.

## v0.10.1 - 2026-09-27

- Bumped the transitive dependencies that carried known advisories:
  `quick-xml` 0.39.4 → 0.41.0 (via `wayland-scanner` 0.31.11), `rustls`
  0.23.41 → 0.23.45, `crossbeam-epoch` 0.9.18 → 0.9.21, and `time` 0.3.36 →
  0.3.55 (via `cookie` 0.18.2). `cargo audit` reports no remaining
  vulnerability; the web dev dependency `vitest` moved to 4.1.11 for the
  `@vitest/mocker` path-traversal fix, clearing `npm audit` as well.
- Split `crates/ayame-core/src/edit.rs` (3,254 lines) into focused modules so
  no file carries the whole overlay. `edit/mod.rs` keeps the session, overlay
  types, line accessors, and the logical-to-original mapping; `edit/mutate.rs`
  the single-line, range, batch, and rectangle mutators; `edit/history.rs` the
  undo/redo generations; `edit/change.rs` the change-history derivation;
  `edit/wal.rs` the crash-log integration; `edit/overlay.rs` the snapshots and
  save-time rebase sources; `edit/save.rs` the byte-exact and re-encoded
  writers; and `edit/tests.rs` the tests. Behaviour is unchanged — the commit
  tail every mutator repeated is now one monomorphized `commit_record` helper,
  so the no-crash-log hot path keeps its allocation-free shape.
- Removed the leftover redirect stubs for the `diff` / `sortdiff` commands that
  moved to ayame-diff in v0.7.0: they are unknown commands again, the stale
  "Comparing files?" README announcement is gone, and the CLI reference no
  longer claims they return a redirect error.

## v0.10.0 - 2026-08-26

- Restored a green build on the current stable toolchain. Rust 1.98 added
  `clippy::chunks_exact_to_as_chunks` and started flagging a test import that
  `use super::*` already provided, which turned the `-D warnings` gate red on
  code that had not changed; the UTF-16 line decoder and EOL sniffer now take
  fixed-size `[u8; 2]` chunks from `as_chunks`, dropping the per-byte indexing
  and its bounds checks.
- Put a signature behind self-update. `ayame update` verified only a SHA-256
  checksum fetched from the same release as the artifact, so anyone able to
  replace one could replace the other; it now walks signature -> checksum ->
  artifact, checking a detached Ed25519 signature over the `.sha256` file
  against a public key baked into the build. A build carrying that key installs
  signed releases only — a missing or unmatched `.sha256.sig` is a hard
  failure, never a fallback — while a build without one keeps the previous
  behaviour and says so. `cargo xtask keygen` and `cargo xtask sign` produce
  and use the key pair, a mismatched pair is refused before anything is
  published, and a malformed public key fails the build rather than the update
  (#191).
- Closed the local race in self-update staging. The staging directory an
  update is downloaded, verified, and installed from was named
  `ayame-update-{pid}-{millis}` and created with `create_dir_all`, so another
  process running as the same user could predict the path, pre-create it, and
  swap the artifact between `verify_sha256` and the install copy. It is now
  named from 128 bits of OS entropy and created exclusively — owner-only in
  the same syscall on Unix — so an existing path is an error instead of an
  adoption (#191).
- Split `serve/state.rs` (2,127 lines) into focused `tabs`, `wal_policy`,
  `ui_state`, and `tail` modules, leaving `AppState`, `Workspace`, the
  documented lock ordering, and the save/reload commit points in a 607-line
  core. Installing a tab, removing one and picking its neighbor, and the three
  reopen variants each have a single implementation now, so adding a per-tab
  field changes one field list rather than four (#107).
- Moved the serve endpoint tests out of the production modules into
  `serve/tests` plus per-module `tests.rs` files, behind one shared
  `test_support` harness for the raw HTTP client, ephemeral server startup,
  WAL options, and scratch fixtures. The router module drops from 2,297 lines
  to 583 and four independently maintained fixture implementations become one;
  every test name is unchanged, so existing filters still work (#118).
- Unified the web editor's three copied flows: the four-way duplicated tail of
  an edit commit, the three overwrite-confirmation retries, and the two
  parallel modal registries. Saving and modal handling now each run through
  one path, which is what makes the focus-restore and Escape behaviour
  consistent across every dialog (#124).
- Gave the web UI one source of truth for its shared definitions. The
  2,909-line `style.css` became six ordered layers under `styles/`, the theme
  palette moved into `themes.json` so the CSS and TypeScript copies can no
  longer drift, the three duplicated encoding tables collapsed into one, and
  the dead rules left behind by earlier work are gone (#126).
- Tightened the web type boundary: the read-path API responses `/api/stat`
  included are generated from the Rust types rather than hand-written, and a
  `tsconfig.strict.json` gate now type-checks the modules that are ready for
  it, so `strict` can be adopted module by module instead of in one sweep
  (#127).
- Made the macOS native menu follow the keymap. The menu was defined three
  times — in Rust, in the web menu bar, and in the keymap — so rebinding a key
  left the native menu showing the old shortcut. It is now built from the same
  keymap the rest of the app uses, and rebinding updates it (#141).
- Put sort, diff, split, and grep in the menus with real shortcuts instead of
  leaving them toolbar-only, and gave grep its own directory browser rather
  than a modal nested inside a modal (#172).
- Added a syntax scheme registry. Schemes can be chosen by hand for the
  current file, bound to an extension, and marked favourite, with the choices
  persisted; the scheme list is data now, so adding one no longer means
  touching the highlighter (#244).
- Added code folding that does not require holding the whole file. Fold ranges
  are discovered lazily around the viewport from the sparse marker index, and
  the current block and its siblings can be moved between directly (#245).
- Added IME-safe input assistance: automatic indent, bracket completion, and
  in-document word completion. Each is bounded and none of them commit while a
  composition is active, so Japanese input is unaffected (#246).
- Added a character and byte inspector showing the Unicode name, category,
  Bidi class, the bytes in the file's own encoding, and a colour preview for
  values that name one (#247).
- Added external tool integration. Files can be opened at a position through a
  `--line`/`--column` deep link, and recognized values in a log line — paths,
  URLs, timestamps — offer the analysis actions that fit them. The link
  surface is typed and validated rather than a general command channel (#248).

## v0.9.0 - 2026-08-08

- Stopped a self-update landing under a running editor from breaking its op
  workers. The server now spawns workers from an executable it fingerprints at
  startup and refuses — with a dedicated `restart_required` error instead of a
  Linux `… (deleted)` spawn failure or a macOS worker from the wrong build —
  once that fingerprint changes; workers re-check the supervisor's version and
  exit rather than run a job from another build. The native app's "update
  installed" dialog now offers to restart, and windows opened after an update
  start the newly installed binary (#137).
- Detected files rewritten outside the editor with tail-follow off, where the
  next save used to bury them silently. The server keeps a per-tab baseline of
  what the open file looked like when the session last read or wrote it —
  seeded on open/reload, carried with parked tabs, and moved by tail follows
  and the session's own saves — exposes it as `/api/disk/check`, and refuses an
  overwrite of the changed file with a 409 `disk_changed` until the request
  says the user chose to overwrite. The client asks on window focus and at save
  time, offering reload or overwrite; the confirm dialog grew an optional third
  button for it (#163).
- Gave replace a scope and a way out. "Replace in selection only" confines
  Replace All to the selected lines and columns — rectangular selections
  included, and matches that only partly overlap the selection are left alone —
  and turns itself on when the replace row opens over a multi-line selection.
  Replace All is now cancelable while it runs, reporting progress and how many
  replacements landed, and the search sweep starts at the selection instead of
  the top of the file. The replacement field gained the find field's Up/Down
  history, a valid pattern the whole-word wrapper cannot accept now says so
  instead of claiming an invalid regular expression, and replacements are
  expanded from the match object so `$1`-style templates survive the
  lookaround the whole-word matcher adds (#173).
- Filled in the tab context menu and freed the last hard-coded shortcuts. Tabs
  can now be closed to the right, all at once, or only the saved ones, and a
  closed tab can be reopened from the menu or `Ctrl+Shift+T` — each entry
  disabled when it would close nothing. Font size (in/out/reset) and paste
  became real keymap actions instead of raw key handling, so they appear in the
  key-bindings editor and the command palette and can be rebound; paste still
  leaves its default `Ctrl+V` to the browser's own clipboard event. Shortcut
  parsing gained a bindable `+`, and a punctuation key now matches its chord
  with or without the `Shift` a keyboard layout needs to type it (#175).
- Stopped `render()` rebuilding every visible row on every frame. Rows carry a
  key over the inputs that decide what they show — the line, the caret's line,
  and an epoch over the shared state that is replaced rather than mutated — so
  a caret move now refills the two rows it touches instead of the whole
  viewport, and a frame that changed nothing refills none. Syntax tokenization
  is memoized per (language, line text) behind a bounded LRU that skips very
  long lines, and the path-to-language lookup is no longer redone per row. Over
  200 caret-move frames on a 500-line TypeScript document (46 visible rows),
  row rebuilds fell from 9,200 to 398 and the measured pass from 10,082ms to
  521ms (#142, follow-up to #128).
- Reduced the CLI's four descriptions of each subcommand to one. A single
  `SUBCOMMANDS` table carries a command's name, aliases, option allow-lists,
  handler and help text; the dispatcher, the parser each handler uses, the
  `COMMANDS:` block of `--help`, and the drift tests all derive from it, so
  adding a subcommand is one row and one handler. New tests close the gaps a
  table cannot: every option a command accepts must appear in `--help`, every
  option must be accepted by its own parser, and every command must appear in
  both CLI references. The first of those found `ayame gen`'s `-q` / `--quiet`
  undocumented anywhere, now written up as a `GEN OPTIONS` section in the help
  and both references. `ayame version` became an ordinary row. Help output is
  otherwise unchanged apart from two lines whose hand-written alignment was one
  space off (#105, following #80).
- Made every `unsafe` in the engine state its contract and turned on
  `undocumented_unsafe_blocks` workspace-wide so a future one cannot skip it.
  The five `Mmap::map` sites now say what invalidates the mapping — another
  process truncating or rotating the file, which no Rust guarantee covers for
  an editor of other people's files — and how the resulting SIGBUS is absorbed
  into a recoverable error instead of aborting. Collapsed three duplications
  behind it: the WAL's snapshot and compaction paths share one `overlay_for`
  decision and one failure message, the two sort merge passes share one
  `merge_pump`, and `comparable_key` became a wrapper over
  `comparable_key_into` (#112).
- Collapsed the transform API from twelve entry points to three. `replace`,
  `case` and `grep-lines` each had a `{_, _with_progress, _parallel,
  _parallel_with_progress}` quartet; parallelism and progress are now fields of
  a `TransformRun` config, so a third axis — cancelling a long GUI operation —
  can be another field instead of another eight functions. The three CLI
  commands each parsed `--jobs`/`--chunk-lines` for themselves and branched
  serial-vs-parallel around near-identical calls; both the parse and the branch
  are gone. Documented why `group`/`top`/`distinct` have no crash-isolation
  hook — only the subcommands `serve` spawns as workers need one — and removed
  the stray one from `group`, which is never spawned (#110).
- Moved the in-flight artifact operations out of a process global and into the
  session, so two `AppState`s in one process no longer share a map, and the
  guard that evicts a finished operation — a `Drop` that can run while a
  request unwinds — no longer reaches for process-wide state. The four
  artifact endpoints (sort, replace, case, grep) became thin plans over one
  driver that owns the materialize/run/cleanup flow, the two worker waiters
  became one supervisor differing only in whether stdout is captured, and the
  `--jobs`/`--chunk-lines` block is written once (#106).
- Covered the self-update's file-writing code, which had none. The zip-slip
  defence is now pinned by an archive built with traversal and absolute entry
  names — verified to fail, on its own assertion, when the guard is removed —
  and the macOS bundle install, its rollback, and the artifact/plan matrix have
  tests. `parse_size` and the serve→worker progress protocol are covered too,
  the latter as a round trip between the worker's formatter and the
  supervisor's parser so the two halves cannot drift. Collapsed three
  duplications in `update.rs`: one detached-PowerShell launcher, one
  component-sequence walk with the comparator as a parameter, and one
  `UpdateVerdict` instead of the same version comparison evaluated separately
  for dry-run and for real (#113).
- Covered the CLI's I/O layer and the desktop window's pure logic, neither of
  which had any tests. The index-cache GC — the one command that deletes files
  — now has its age and size boundaries, its dry-run/real agreement, and its
  refusal to touch anything but `.idx` files pinned. The sort and group output
  writers are checked for byte preservation across Shift_JIS, CRLF and a BOM,
  for giving a moved unterminated final line a terminator, for refusing an
  existing target, and for leaving no scratch behind. `gui.rs` gained tests for
  its title handling, its environment flags, and a window-state round trip
  including the rule that quitting maximized keeps the geometry underneath
  (#187).

## v0.8.7 - 2026-08-05

- Replaced the frontend's flat mutable state bag with a typed `AppState`
  grouped into view, search, analysis, markers, doc, opener, and caret
  responsibilities, moved the opener's transient mode and promise resolver out
  of application state, and routed selection, search-hit, and active-line
  updates through render-scheduling setters (#260).
- Bounded editor render work: caret hit-testing now measures each row once and
  moves a Range boundary instead of alternating writes and layout reads,
  search/analysis ticks reuse their DOM, and settings persistence is debounced
  with wallpaper data URLs kept in a separate storage key with legacy
  migration. On the measured workload layout events fell from 1,303 to 4 and
  serialized settings bytes from 10,490,410 to 430 (#261).
- Shortened cold release builds from 199.98s to 156.78s (-21.6%) by compiling
  `ayame-cli` with 16 codegen units while keeping `ayame-core` at one, and
  dropped the unused `oxc_codegen` sourcemap feature with its five exclusive
  lockfile packages (#263).
- Split `/api/edit/save` into converted, copy, and in-place modes with
  documented lock ordering, shared the save-encoding parser with the
  reopen-with-encoding path, and completed the `ApiError` migration. Wire
  responses are unchanged (#264).
- Replaced the ad-hoc `ayame:*` string-prefix native IPC with a serde-tagged
  JSON envelope shared by the TypeScript send sites and the Rust decoder.
  Malformed or unknown messages are now rejected and logged instead of
  becoming empty dialog requests, structured values such as Windows paths
  containing colons survive the bridge, and window reveal/close have single
  implementations (#265).
- Centralized ordinary staged-file publication in
  `ayame_core::replace_with_staged` with one collision-resistant sibling
  temp-path generator shared by edit, transform, split, and server
  export/sort/marker saves, while keeping the WAL `.old` recovery protocol and
  the live-mmap in-place save transition intentionally distinct (#266).

## v0.8.6 - 2026-07-25

- Reduced `search.ts`, `menus.ts`, and `workspace.ts` to compatibility facades
  and split their responsibilities into dedicated modules: search bar,
  replace, and grep; menu actions, UI, keymap, palette, context menu, and menu
  bar; file opening, browsing, recents, and tabs. Save-service wiring moved
  from import time to `initWorkspace()` (#258, #259).
- Made app, save, and menu initialization explicit and repeat-safe, validated
  regular expressions before wrapping them in word boundaries so invalid
  search patterns fall back to a literal search, and added regression coverage
  for the virtualization, caret, search/replace, and line-edit risk paths
  (#257).

## v0.8.5 - 2026-07-25

- Eliminated the frontend's circular import graph — one strongly connected
  component spanning 13 feature modules — by splitting status, text, modal,
  menu-surface, grep, and selection concerns into acyclic modules and
  inverting cross-feature integration through explicit registration
  boundaries. A TypeScript-AST circular import checker now runs in the
  existing GitHub Actions frontend job (#256).

## v0.8.4 - 2026-07-25

- Added an 88px document minimap with cached line shapes, inserted-line,
  selection, search, caret, and viewport overlays, mouse scrubbing, keyboard
  navigation, and View/Settings toggles. Its proportional window reads only
  the existing bounded line cache, including for ten-billion-line files
  (#144).
- Split the GitHub Actions validation pipeline into independent frontend,
  formatting, lint, test, feature-matrix, release-build, MSRV, type-binding,
  and Windows metadata jobs so pull requests use repository-native
  parallelism without moving CI providers.

## v0.8.3 - 2026-07-23

- Added a sparse, ordered marker foundation and line bookmarks that keep
  storage proportional to admitted markers rather than document line count.
  Bookmark navigation, viewport rendering, edit/undo coordinate tracking,
  bounded previews, matched-line registration, and streaming export remain
  usable for multi-billion-line documents (#241).
- Added progressive multi-rule log analysis with persisted literal/regex
  profiles, semantic colors, exact counts, bounded sparse positions, fixed
  2,048-bin overviews, cancellation, tail-aware incremental scanning, result
  export, and matched-line bookmarks (#242).
- Added saved, unsaved, and deletion change-history markers derived from the
  editor's sparse overlays. The gutter and position pane share one marker
  source across save races, failures, undo/redo, rectangular and multi-cursor
  edits, logical EOF deletions, and WAL recovery (#243).
- Kept line numbers and their change markers visible during horizontal scroll,
  sized each gutter to the document's actual maximum line-number digits, and
  separated the gutter from editor content with tokenized semantic surfaces
  and borders (#251, #252, #253).
- Added same-window drag reordering for tabs, automatic active-tab scrolling,
  a localized All Tabs menu for overflow navigation, and a larger tab-close
  target (#166).
- Organized Settings into Appearance, Editor, Application, and Advanced
  sections with incremental search and a bulk Restore Defaults action (#165).
  User-authored custom themes and background images remain available after a
  reset.
- Added Close Tab, Save All, and direct recent-file entries to the File menu
  (#167). Save All processes modified tabs sequentially and restores the
  previously active tab when it finishes.
- Systematized visual design tokens for editor/UI font size, line height, layer
  order, and intentional subpixel geometry (#178). Components now consume
  named typography and layering variables instead of local values. Older
  embedded engines receive readable color and acrylic fallbacks when
  `color-mix()` or backdrop filters are unavailable.
- Routed component padding, margins, and gaps through a shared 4px spacing
  scale with 2px half-steps (#149). Legacy off-grid layout values are
  normalized, while the two 1px inline-glyph adjustments are documented and
  isolated as optical exceptions.
- Unified editor sizing into one effective pixel value (#170). Settings now
  offers synchronized slider and numeric inputs, Ctrl/Cmd+wheel and +/- adjust
  the same persisted font size, and the status bar shows the exact px value.
  Existing font-size × zoom settings migrate to their previous visible size.
- Reclaimed 47px of vertical editor space by placing the compact undo/redo and
  tools toolbar in the menubar row (#148). The dedicated toolbar strip no
  longer pushes the tab bar and editor down, while contextual theme/keymap
  actions remain right-aligned and narrow layouts keep the tools entry visible.
- Replaced the web editor's single transient status message with a notification
  queue (#177). Consecutive operation results now remain visible for their own
  lifetime, informational messages expire independently, and errors stay until
  dismissed. Notifications are separate from persistent editor status and use
  polite or assertive announcements according to severity.
- Added SignPath Foundation application readiness: Windows release binaries now
  embed and validate product/version metadata, and the public signing policy,
  privacy disclosure, and community conduct rules are explicit.
- Made the self-update stack optional for server-only source builds (#117).
  Default and GUI builds still include `ayame update` / `ayame remove`, while
  `--no-default-features` omits reqwest/rustls, SHA-256, and zip and returns an
  actionable package-manager/rebuild message for those commands. CI now gates
  default, server-only, and GUI feature combinations. On the same Linux x86_64
  host with empty target directories, the server-only clean release build took
  61.343s instead of 92.222s (33.5% less), and the stripped binary was
  5,825,456 instead of 8,521,496 bytes (31.6% smaller); these figures are
  environment-specific.

## v0.8.1 - 2026-07-18

- Unified interactive state feedback in the web editor (#193). Buttons, tabs,
  fields, rows, menus, and the scrollbar now share motion tokens with the
  existing reduced-motion override; active search toggles respond on hover,
  invalid controls share one danger-ring treatment, and editor/folder-search
  matches share one highlight treatment. The replace row now expands in sync
  with its chevron while remaining inert and hidden from assistive technology
  when collapsed.
- Unified the documentation language experience around the header selector.
  English and Japanese now share one translated navigation structure, switch
  between matching pages, and no longer duplicate language links in page
  content or show both languages in the sidebar.

## v0.8.0 - 2026-07-16

- The native desktop app now cleans up its scratch on exit and reaps dead
  sessions' leftovers on startup (#138). Graceful shutdown cleanup (uploads,
  untitled buffers, unsaved sort results, in-place aside files, clean-session
  WAL) was CLI `serve`-only; the GUI leaked all of it every session — up to
  several GiB, and Windows %TEMP% is never auto-swept. The window close path
  now runs the same cleanup, and startup reaps `ayame-*` scratch left by
  crashed/killed prior processes whose PID is no longer alive (own and
  live-sibling sessions are spared).
- The build now fails on recoverable TypeScript syntax errors (#115). oxc
  recovers from many TS syntax errors without panicking, so a broken module
  was silently type-stripped into wrong JS and embedded into release
  binaries — `tsc` gates CI but not local or release builds. The TS→JS step
  now asserts the parser reported no diagnostics and names the offending
  file.
- Two error variants that carried the wrong meaning as strings are now
  structured (#111). An existing target was reported as `Conflict(String)`
  with the path baked into the message, and only the two save endpoints that
  remembered to re-synthesize it returned the stable "exists" code; the new
  `TargetExists { path }` maps to 409/"exists" on every endpoint. A
  truncated spill record — an engine/storage fault — was reported as
  `Error::Search` and surfaced as HTTP 400, blaming the user's input; the
  new `Corrupted` variant maps to 500.
- Removed a process-abort risk in `serve` (#106). `ops.rs` guarded the
  global artifact-op map and each op's message with `.lock().unwrap()`, one
  of them inside `OperationGuard::drop` — which can run while unwinding a
  panicking request, so a poisoned mutex meant a double panic and a whole
  process abort. All seven lock sites now go through a `lock_recover` helper
  that recovers from poisoning, mirroring the policy `state.rs` already
  upheld for its RwLocks.
- `group`/`top`/`distinct` no longer accept `-k 0` (#105). `parse_key` was
  missing the 1-based check `parse_keys` already had, so `-k 0` silently
  degraded to a whole-line key; it now fails cleanly with the same error.
  `--budget`'s 256 MiB default is shared with core's `DEFAULT_BUDGET_BYTES`
  instead of being hardcoded twice, and the CLI drift guard now reads
  `run()`'s dispatch arms out of the source (the hand-copied list it
  replaced had silently dropped `grep-lines` — a guard that could not
  guard).
- Accessibility pass over the editor UI (#152, #160, #161, #184). Hint,
  placeholder, and disabled text used `--fg-faint`, which failed WCAG AA
  against `--bg` in all seven themes (2.19–3.66:1) at 11px — it is now
  ≥4.6:1, and disabled buttons no longer double-dim into sub-2:1. Modals
  gained a focus trap and an inert backdrop, so Tab and the screen-reader
  cursor can no longer escape behind an open dialog. The menubar, which
  declared `role=menubar` while wiring only click, now implements the ARIA
  keyboard contract (roving tabindex, arrows, Home/End, Enter/Space, Esc,
  F10). The progress overlay gained role/aria-modal/aria-live, focus on
  Cancel, and Esc-to-cancel — previously it was pointer-only.
- Fixed a start-up dead end and several UX inconsistencies (#174, #186,
  #169, #153). The welcome opener refused to close while no document was
  open (Esc, ✕, and the backdrop all inert, with no "New File" action), so
  the only way out was to open a file; it now closes onto a fresh untitled
  buffer and offers New File. The apply-theme/apply-keymap buttons appeared
  only on a `*.ayame-theme.json` / `*.ayame-keys.json` tab and shoved
  undo/redo sideways when they did — they now occupy their own right-aligned
  lane. Menubar Edit > Cut/Copy now disables without a selection, matching
  the context menu. The encoding-convert modal takes Enter to confirm, and
  its destructive "reopen" (which discards edits) is now visually and
  textually distinguished from "convert and save". The theme now defaults to
  following the OS light/dark preference, with an explicit choice still
  winning and `theme-color` tracking the active theme.
- Find, replace, and command-palette inputs gained persistent localized
  accessible names; the opener and prompt labels are associated with their
  inputs, and the match count is an atomic polite status region (#182). The
  opener is keyboard-navigable — recent files and directory entries are
  listbox options with active-descendant state, reachable from the path
  input with arrows/Home/End, activated with Enter/Space (#185).
- The find bar's "N / total" count now updates live while typing (#162). It
  rebuilt the highlight matcher on every keystroke but only refreshed the
  count on Enter or an option toggle, so the count read stale mid-type. The
  refresh is debounced 120ms and reuses the existing cancellation.
- Localization gaps closed: grouped numbers format with the active UI locale
  instead of a hardcoded en-US, and every stable server error code resolves
  through the ordinary ja/en tables (#176). Four literals that bypassed the
  i18n table — the opener's "PC" root, the " (BOM)" suffix, "Mixed"/"None"
  EOL, and the "[EOF]" marker — now resolve through `t()`, and file sizes
  take the locale's decimal separator (#189). Each locale now declares a
  writing direction that drives `document.dir` alongside `lang`, so an RTL
  language stays data-only to add (#190) — the CSS logical-property
  migration follows once one ships.
- macOS renders stored `Ctrl`/`Alt`/`Shift` shortcuts as native `⌘`/`⌥`/`⇧`
  glyphs; Windows and Linux labels and the cross-platform stored format are
  unchanged (#164).
- Added English and Japanese documentation (#136).
- Windows releases can now be Authenticode-signed via SignPath Foundation
  (#226). Signing is optional — an unconfigured repo still publishes
  unsigned builds, and a partially configured one fails rather than
  silently shipping unsigned. The signed executable replaces the staged one
  and its SHA256 is regenerated before publishing.

## v0.7.6 - 2026-07-14

- Worker scratch and sort spill no longer default to `env::temp_dir()` — on
  Linux that is usually tmpfs (RAM), so materializing a dirty multi-GB file or
  spilling a large sort there could ENOSPC/OOM, contradicting the
  bounded-memory design. They now default to a disk-backed `scratch/` under
  the per-user cache root, and serve/gui gained `--scratch-dir` (plus
  `$AYAME_SCRATCH_DIR`); `--cache-dir` also relocates scratch. `sort`/`group`
  still take `--spill-dir`. (#140)
- Declared a minimum supported Rust version (1.95) and added a pinned-toolchain
  CI job that enforces it. The build script's TS→JS step depends on oxc 0.138,
  whose `oxc_transformer` needs Rust 1.95's `if let` match guards but
  under-declares its own floor as 1.94; on a slightly older stable toolchain
  the build failed with a cryptic `error[E0658]: if let guards are
  experimental` deep inside the dependency. cargo now reports "requires rustc
  1.95" up front, and the `msrv` CI job (which the floating-`stable` job can't
  substitute for) fails if a future dependency raises the real minimum. (#195)

## v0.7.5 - 2026-07-14

- All four data ops now share one key normalization (#198): keys decode in the
  document encoding and NFC-normalize before comparison, so a composed `café`
  (U+00E9) and its decomposed form (`e`+U+0301) sort together, land in the
  same group bucket, and count as one distinct value. group previously skipped
  normalization and distinct hashed raw bytes, so the same data produced
  different groupings per op.

## v0.7.4 - 2026-07-13

- Hardened the local editor UI with a same-origin Content Security Policy,
  MIME-sniffing protection, and frame denial on every response. The policy
  keeps the app's runtime layout styles and local `data:` wallpaper images
  working while blocking foreign scripts, connections, embedding, objects,
  forms, and workers. (#192)

## v0.7.3 - 2026-07-13

- Data ops now understand RFC-4180 records (#199): with `--csv`, a quoted
  field containing a newline keys as ONE record for sort/group/distinct/top
  instead of two broken "lines" — Excel/pandas exports with embedded newlines
  finally aggregate correctly. Multi-line records are merged by quote parity
  as zero-copy slices of the mmap, sort's ordering/offset artifacts are
  record-numbered (a sorted multi-line record moves byte-exactly as one unit),
  top selections carry their full byte range, and a stray unclosed quote is
  capped (4096 lines / 8 MiB per record) instead of fusing the rest of the
  file into a single record. Non-CSV mode is unchanged.

## v0.7.2 - 2026-07-13

- Fixed three encoding/EOL detection failures (#196): ASCII-heavy UTF-16
  without a BOM is now detected by NUL-byte parity instead of short-circuiting
  to UTF-8 (which rendered interleaved NULs and built garbage sort keys);
  ISO-2022-JP is a first-class encoding — detected by its JIS escape sequences
  (deliberately not by the `ESC ( B` designation that also appears in colored
  terminal logs), decoded, searchable (always through the decoded-text plan,
  since raw-byte scans both miss mid-run matches and false-positive on escape
  bytes), and available to convert-save and `--encoding`; and classic-Mac
  CR-only files finally split into lines — the line index can now terminate on
  lone `\r`, so `stat` no longer reports "1 line" next to "line ending CR",
  and sort/group/split/tail-follow see real records. Cached indexes remember
  their newline strategy, so an LF index cached by an older build cannot serve
  a CR-only file.

## v0.7.1 - 2026-07-13

- group-by aggregates are now deterministic and clean: `sum`/`avg` accumulate
  through an exact (correctly-rounded, order-independent) summation, so the
  result no longer changes with the spill budget or loses low bits past 2^53;
  non-finite value strings (`NaN`, `inf`, `1e999`…) no longer poison a group's
  aggregates; and `min`/`max` report nothing instead of leaking the internal
  `±inf` sentinels when a group has no numeric values. (#197)
- The bounded-memory contract now survives files with no (or absurdly distant)
  newlines: view APIs decode at most 4 MiB per line (`Line.truncated` /
  `EditLine.truncated` report the cut, `ayame line` and sorted outputs still
  decode in full), op keys for sort/group/top/distinct are built from at most
  the first 64 KiB of a field (longer fields fall back to sort's stable
  original-order tie-break), and a match's character column is computed with a
  streaming counter instead of decoding the whole line prefix. In-place edits
  of over-cap lines are refused with a clear error instead of silently
  truncating them, and selection export refuses truncated lines. (#201)
- sort/group no longer strand spill runs, partial `*.ordering.bin` /
  `*.lines.bin` artifacts, or their private spill directory when an operation
  fails or a callback panics mid-run — cleanup now runs in a drop guard
  covering every exit path. (#201)
- The editor no longer dies with an uncatchable `SIGBUS` when another process
  truncates (or rotates a shorter file over) a file it has memory-mapped. A
  process-wide fault absorber (`ayame-core::mapfault`) turns the fault into a
  sticky per-mapping flag; every read path — viewport, search, sort/group/
  distinct/top scans, grep's per-file maps, and the spill offset tables —
  now surfaces a clean "base file changed on disk" error (HTTP 409 in the web
  UI) and requires a reopen, instead of aborting the whole process. Save,
  split, sort and transform verify the base file before committing output, so
  bytes read through a shrunk mapping can never be laundered into a saved
  file. (#200)

## v0.7.0 - 2026-07-12

- **Breaking:** removed the `diff` / `sortdiff` implementations, `/api/diff`,
  the Web two-file diff view, native/menu commands, diff-only CSS and tests.
  Comparison now lives in [ayame-diff](https://github.com/ayame-editor/ayame-diff):
  replace `ayame diff OLD NEW` with `ayame-diff text OLD NEW`, and replace
  `ayame sortdiff OLD NEW` with `ayame-diff sorted OLD NEW`. The old CLI names
  return an actionable migration error for this release. (#94–#104)
- Improved keyboard and assistive-technology support: search toggles expose
  their labels and pressed state, status controls announce their values, the
  command palette tracks its active option, all major controls have a visible
  theme-aware focus ring, and persistent motion stops when the OS requests
  reduced motion. (#156, #171, #183)
- Made each visual theme own its syntax palette, with genuinely monochrome
  highlighting in Mono Paper, and removed duplicate menu entries and the
  double-bound encoding conversion action. (#154, #181)

## v0.6.1 - 2026-07-12

- Stopped `/api/lines` viewport reads from deep-cloning up to 256 undo/redo
  generations on every scroll or edit refresh. Read snapshots now copy only the
  sparse overlay and required generation metadata while preserving identical
  rendered content. (#139)

## v0.6.0 - 2026-07-12

- Hardened `cargo xtask release`: workspace versions are now read and edited
  structurally, Cargo metadata is parsed as JSON, release phases are separated,
  and GitHub Actions polling is pinned to the exact release commit instead of
  whichever Release run happens to be newest. (#145)
- Unified Web UI typography, control radii, shadows, syntax colors, and diff
  colors behind semantic design tokens shared with ayame-diff. Dark and black
  themes now define their own accent/status colors, inline deletions/additions
  use distinct red/green word tokens, and the default runtime monospace stack
  retains Japanese CJK fallbacks. Added token-drift tests. (#131, #132, #133,
  #134, #135)
- Deprecated the `diff` and `sortdiff` subcommands (#94). They now print a
  notice pointing to the sister project
  [ayame-diff](https://github.com/ayame-editor/ayame-diff), whose `text` / `sorted`
  subcommands supersede them; the editor's copy is frozen and slated for removal
  in a later release (see #93, #104). The notice goes to stderr (stdout output
  is unchanged) and can be silenced with `AYAME_NO_DEPRECATION`.

- Added standalone app self-update and removal commands: `ayame update`
  resolves GitHub Releases, verifies `.sha256`, installs the matching
  Linux/Windows/macOS artifact, and `ayame remove` removes standalone installs
  with confirmation / dry-run support. Managed installs from Nix, Homebrew, and
  Scoop are detected and left to their package manager instead.
- Added startup update checks in the native desktop app. After the window is
  shown, Ayame checks for a newer standalone release in the background, asks the
  user before installing, and can be disabled from Settings with 起動時に更新を確認
  / Check for updates on startup.
- Added Nix development shell files, Homebrew/Scoop packaging stubs, packaging
  documentation, and a redesigned MkDocs landing page.
- Refactored the out-of-core data ops (#81.1, the last of #81): `sort` and
  `group` no longer each hand-roll the external-merge machinery. A shared
  `ops/spill.rs` now owns the run codec, run reader, sorted-run writer, and
  k-way-merge heap element, generic over the payload each op carries (the line
  number for sort, the aggregate accumulator for group); the two keep only their
  distinct merge policy (sort's bounded multi-pass fan-in vs group's
  single-pass key fold). The whole-document scan loop that was copy-pasted
  across sort/group/top/distinct moved behind `Document::for_each_raw_line` /
  `try_for_each_raw_line`, and the 256 MiB spill budget lives in one constant.
  Behavior-preserving — the existing spill-equivalence and stable-sort tests
  hold, plus a new group spill-vs-in-memory differential test and a
  reverse-sort-with-spill stability test.
- Fixed the "名前を付けて保存" overwrite confirmation not appearing when saving
  onto an existing file by a typed path (browser build): structured API errors
  (v0.5.15) attach a `code` to every response, and the exists-check was
  short-circuiting on any code instead of falling back to the "already exists"
  message — so the main save endpoint's conflict was misread as a hard error.
- Fixed a slow memory leak in `ayame serve`: progress-tracked operations (sort,
  split, grep-save, replace, case) registered a per-run entry that was never
  removed, so a long session accumulated one handle per operation. Entries are
  now evicted when the operation finishes.
- Added a confirmation before in-place Sort and a non-destructive "sort into a
  new file" choice: the sort dialog now offers 新しいタブにソート結果を作成 /
  現在のファイルを上書き, and overwriting asks first because it reorders the file
  on disk and clears undo history. (#77)
- Added determinate progress and a Cancel button to long operations (sort,
  split, grep-save): the busy overlay shows a progress bar fed by the worker's
  line count via `/api/ops/status`, cancels the worker child through
  `/api/ops/cancel`, and now blocks edits behind it — so a finished op can no
  longer be thrown away by a racing edit (409). CLI workers gained a
  `--progress` line-counter on stderr. (#78)
- Added file/folder pickers for the two-file diff target and the folder-grep
  root, replacing hand-typed absolute paths, and Ctrl+PageDown / Ctrl+PageUp
  shortcuts (rebindable, in the command palette) to switch tabs. (#79)
- CLI consistency pass: adopted grep-style exit codes (0 = match, 1 = `search`
  found nothing, 2 = error), added `--json` to `group` / `top` / `distinct` /
  `cache`, moved the `cache` info/gc/clear reports to stderr so stdout stays
  pipeable, and regenerated the help text and `CLI_REFERENCE` to cover `case`'s
  seven modes, `sort --reverse/--budget/--spill-dir`, and `split --json`. (#80)
- Structured API errors: responses are now JSON `{code, message}` behind an
  `ApiError` type that maps `ayame_core::Error::Conflict` to HTTP 409, so the
  web client branches on a stable machine-readable code (e.g. `exists`) instead
  of matching Japanese message text. Also deduped the two breadcrumb renderers
  into `renderPathCrumbs` and added a round-trip test that pins the serve→worker
  CLI argument contract. (#81)
- Fixed Settings labels wrapping onto a second line in both Japanese and
  English: the label column is now sized per locale to its longest label and
  never wraps; on phone widths the label stacks above its control instead.
- Added a custom-image background option: 背景 is now デフォルト / 単色 /
  カスタム画像. A picked image persists in Settings (4MB cap) and covers the
  desk over the theme paper, with a re-pick row showing the current file name.
  The 単色 option drops its （全単色配慮） parenthetical.
- Added a confirmation dialog before 既定に戻す resets all key bindings.
- Fixed the last line and the `[EOF]` marker being clipped at the bottom of
  the scroll range on large files: the fully-scrolled position now shows the
  final row in full instead of hanging it past the viewport edge.
- Added "grep して保存" (Tools menu, `/api/grep/save`, `ayame grep-lines`):
  extract only the lines matching a pattern — with the search bar's exact
  regex / case / whole-word semantics, unsaved edits included — into a file
  picked with the save dialog. Streams through an isolated worker with the
  same `--jobs` / `--chunk-lines` parallelism as replace, so multi-GB files
  complete in bounded memory. (#38)
- Added dirty-tab handoff between native windows: dragging an unsaved tab to
  another Ayame window (or out into a new one) now moves the unsaved edits
  with it. The source window detaches the tab keeping its fsynced crash log
  (`/api/tabs/detach`), and the adopting window replays that log silently —
  no crash prompt, no data loss. Untitled buffers still stay put. (#35)
- Added per-column graduations to the column ruler: a short tick every
  column and a taller one every 5, sakura-editor style, drawn with repeating
  CSS gradients so no DOM node exists per column. (#43)
- Fixed the window/taskbar icon looking vertically stretched: the flower
  mark is widened to a near-square silhouette (like the favicon) and reads
  bolder at 16x16 titlebar size; its aspect ratio is now unit-tested. (#51)
- Fixed new/untitled buffers silently saving into the temp scratch folder:
  the scratch-directory rename broke untitled detection, so 保存 overwrote
  `%TEMP%\ayame-srv-untitled-…\untitled.txt` without a dialog. Untitled
  buffers (and 名前を付けて保存) always go through a save dialog again, even
  when a previous save folder is remembered.
- Changed the first-run save/browse suggestion to the executable's folder
  instead of the temp scratch directory (前回の保存先 takes over once set).
- Added OS-native open/save dialogs in the desktop (gui) build via rfd; the
  browser build keeps the in-app picker.
- Added Windows drive navigation to the in-app picker and file tree: a
  virtual "PC" level lists all ready drives, reachable from every drive root.
- Moved case conversion from the 選択 menu to the ツール menu and added
  camelCase / PascalCase / snake_case / kebab-case / CONSTANT_CASE styles.
  Whole-file conversion (`ayame case`, `/api/case/save`) accepts the new
  styles too and can now run chunk-parallel like replace (`--jobs` /
  `--chunk-lines`).
- Fixed the caret and mouse hit-testing drifting away from the real insert
  position on lines containing tabs (e.g. TSV files): tab stops resolve
  relative to the row including the line-number gutter, and the measurement
  probe now replicates that geometry.
- Fixed whole-file upper/lower conversion corrupting non-ASCII characters in
  UTF-16 files; UTF-16 lines now convert through decode → transform → encode.
- Added session restore for open tabs, active tab persistence, and shared
  server-backed recent-file/search-history state across native windows.
- Expanded UTF-16LE/UTF-16BE support for opening, reopening, converting, saving,
  search indexing, and folder grep.
- Improved Replace All so large result sets are paged automatically and applied
  against the original match set instead of stopping after the first chunk.
- Expanded Settings visibility controls and macOS native menus, including
  dynamic language refresh for the native menu bar.
- Added lightweight visible-row syntax highlighting for common code, JSON,
  Markdown, YAML, SQL, shell, and log files, with a View/Settings toggle.
- Added safe tab drag support for native-window workflows: clean tabs can move
  to another Ayame tabbar or drag out into a new window, while dirty tabs are
  kept in place to avoid losing unsaved edits.
- Added a complete CLI reference for every public `ayame` subcommand.
- Added architecture documentation for the Rust core, local server, web UI,
  crash-recovery WAL, type generation, and release automation.
- Added contributor guidance covering CI gates, Japanese documentation sync, and
  screenshot refreshes.
- Added documentation screenshots and expanded shortcut coverage for GUI actions
  that are configurable but unassigned by default.
- Fixed a case-insensitive literal replace expanding `$` in the replacement as
  capture-group syntax, so a literal `$10` silently became empty; non-regex
  replaces now emit the replacement verbatim. (#67)
- Fixed `diff --side-by-side` panicking on CJK / multibyte lines longer than the
  column width (byte-index truncation split a character). (#69)
- Fixed the default keymap giving Alt+W to both タブを閉じる and the whole-word
  search toggle — Alt+W closed the tab and the toggle was unreachable; Alt+W is
  now the search toggle only. (#70)
- Fixed the "Match Case" find-bar button being inverted: it toggled the
  ignore-case flag, so its lit state and label disagreed. It now lights up when
  case is actually matched. (#70)
- Fixed the final session snapshot being lost on page unload (a plain fetch was
  aborted); it is now flushed with `sendBeacon`. (#73)
- Fixed the two-file diff summary line ("N hunk / … hunk omitted") being
  hardcoded English; it now uses the i18n tables. (#74)
- Fixed uploaded / sort-result scratch tabs being written into the restorable
  session and failing to reopen, by using the authoritative scratch-path
  detection. (#75)
- Fixed search on UTF-16 files: literal matches at misaligned (odd) byte offsets
  are rejected, and case-insensitive / regex queries decode each line first
  instead of scanning interleaved-NUL bytes and matching nothing. (#68)
- Fixed Backspace / Delete doing nothing on a zero-width rectangular (column)
  selection; they now delete one character per covered line and keep the column
  caret alive for repeats. (#74)
- Fixed long operations (Replace All, sort, grep, diff) not blocking editor
  input: the busy overlay now counts as a modal, so typing or IME input can no
  longer be spliced into a running operation and invalidate it. (#72)
- Fixed the Enter that confirms a Japanese (IME) conversion also inserting a
  stray newline in the WebKit / WKWebView build (Safari and the macOS app): that
  post-composition Enter is now swallowed. (#71)
- Fixed F3 / Shift+F3 resuming from a stale byte anchor after an edit shifted the
  text, which could skip a match or land mid-character; search anchors are now
  dropped on every edit so the next step re-anchors from the caret. (#74)
- Fixed opening a file wiping the server-stored search history / session when the
  initial UI-state load had failed: a partial write now re-reads the current
  state first and skips the write rather than overwriting it with empties. (#73)
- Fixed find / search / two-file diff on a buffer with unsaved edits re-running
  encoding auto-detection instead of honoring an encoding the user had chosen
  with "reopen with encoding", so Japanese queries could stop matching after an
  edit; the dirty snapshot now opens under the live document's encoding. (#75)
- Fixed tail-follow (`tail -f`) re-scanning the whole file and writing a fresh
  index-cache blob on every poll of a growing file, leaving an unbounded trail of
  dead cache blobs on disk; growth is now followed without the index cache. (#76)

Release artifacts are published from GitHub Actions and listed on the
[releases page](https://github.com/ayame-editor/ayame-editor/releases).
