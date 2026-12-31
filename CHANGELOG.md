# Changelog

---

## [1.15.1] - 2026-12-31

### Fixed
- A turn keeps its output when its tab is closed or evicted by a fourth chat: every chat is mounted once and the panel only shows its element, so the running turn writes into the chat that started it and its end is saved
- The opened card of a stopped tool shows its text as a result, no longer under "Error" with the raw payload
- A failed automatic update shows its reason instead of a generic message, and logs the cause
- The suggested next message comes back when the composer is emptied again: typing, pasting, an attachment or looking at the history only hide it, while Esc, sending the message, a new turn or a change of mode, model or effort drop it for good
- The tool row of the main model stays still while it only waits for the sidekick, with HTTP models and CLI agents alike; it shimmers as before when another tool runs too
- The name of the sidekick no longer shimmers while it works: its icon still turns and its tool row still shimmers

---

## [1.15.0] - 2026-12-28

### Added
- Settings → Integrated browser: install, report or remove the browser engine on this computer from one section; turning the browser off closes its pages and ends its calls, and a deleted chat leaves no screenshots behind

### Changed
- Every Kora tool of the chat is named in the interface language, and every label of the permission card is translated
- Composer: no empty band under a pasted image, and a tone instead of the border on attached images and screenshot previews; one image lightbox serves attached images and screenshot previews alike

### Fixed
- Text between two tool calls is no longer lost, and the end of the reasoning is kept when a turn closes
- A tool of an HTTP turn belongs to the chat of its turn: mode, permission rules, confirmation card and Stop no longer follow the chat that started last, so a second chat in Build no longer removes the confirmation from the first
- The tools ask in the mode Kora Turn chose for the turn, not in the mode of a turn that ran before it
- A delegation in OpenCode execute code no longer carries another call of the same code past a permission rule, and rules that fail to load once do not approve OpenCode code that is not proven to be only Kora calls
- A CLI turn that ends by itself closes the cards of its chat, a stopped CLI turn that ends late leaves the newer turn alone, and a CLI agent stopped before it starts does not start

---

## [1.14.0] - 2026-12-24

### Added
- Knowledge base panel (sidebar brain button, command palette, Settings group): browse, classify, search and edit the Markdown of the Brain (~/.agents/brain, ~/.brain) and the project documentation/docs folders, with templates for new entries, a conflict view when a file changed elsewhere, and unsaved text kept when the panel closes; file tools also reach the Brain of this computer from every project session, with the mode's confirmation on writes
- /btw side questions read and search with read-only tools for up to 20 steps, take files, folders and images like a normal message, and the panel has its own reply field showing what was read, with "Bring to chat" and "Open in a new chat"; follow-ups know what the earlier answers read
- CLI model catalogs refresh without sending a message: Claude Code, OpenCode and Devin lists refresh at startup, when the model selector opens and from the Claude Code settings button, and a catalog read from disk stays unconfirmed until the first successful refresh

### Changed
- Queue after a failed turn no longer sits silent: the composer says the queue stopped and offers "Send now" on the head message
- The Git panel lists modified files from subfolders and the current branch, can abort a merge or rebase, and signs commits only when git.gpgsign is true

### Fixed
- Language servers start, answer and stop with the app (the process was never registered and its answers never read), and a reloaded page starts its document versions again instead of being ignored by the backend
- A Goal keeps running while another session is on screen, stops when its session or project is closed, survives the chat moving to another panel or to the background, and gets its verdict with Claude Code on its own process
- Stop now works from outside: Telegram /stop and the Stop button wait for the app's answer, Stop from the phone also cancels CLI turns and the Goal, and Stop on the pairing panel closes the phone's link
- Compaction keeps the recent messages the summary does not cover, records every compaction path in one place, sends the whole conversation after a reopen, starts at the chosen threshold, and keeps the work of the running turn when it compacts midway
- The final answer never runs a tool named in its text, text steps complete without a timer so the queue starts at turn end even with the window hidden, and auto-continue keeps the history of every step of the call instead of only the last one

---

## [1.13.6] - 2026-12-18

### Added
- Confirmation card choices "Allow for this session" and "Allow with global rule" replace the project-scoped "Always allow", matching the Kora CLI; suggested path rules anchor to the home or filesystem root
- Kora default ask rules in every mode for irreversible remote commands (gh repo delete, terraform destroy, kubectl delete, aws s3 rm --recursive, wrangler delete, forced git push) and for commands printing credential files or .env in Ask and Plan modes
- Sidebar: star sessions and filter by star, Filter and Order menus, sort projects and sessions alphabetically or by turn, restore alphabetical order, icon-only filter row, single header row with active filters as chips, project menu entry is Settings with a cog, new projects get their own rail color
- "Waiting for you" purple dot for sessions whose turn ended on a question, confirmation or plan, in sidebar, Telegram and the phone
- System notifications keep a copy in the bell (one per session), a notification sound choice in Settings with preview, and clicking the system notification opens its session
- Notification bell stands out while a notice is unread: lit with the severity colour, solid badge, shakes once on arrival
- Italian localization for chat, composer, questions, plan approval and todo views
- Next-prompt suggestion for chats that finished in the background, asked once when the chat is opened; each message keeps its last 2000 characters so long tool turns still produce a suggestion, with fallback Apple FM → HTTP sidekick → session model

### Changed
- Release workflow is manual dispatch only; a pushed v* tag no longer starts a release

### Fixed
- One writer per session shared with the Kora CLI: turns and saves take <root>/sessions/<id>.lock, a chat shows "In use in the CLI" while the CLI works, messages queue and start by themselves, and an old copy of the chat never removes the CLI's messages
- A turn no longer starts before the transcript is loaded, so messages from Telegram, the phone or another session are no longer lost
- A peer message saved in the queue starts by itself in a session that is not open after a restart
- Favorites menu star shows the result of the click
- A safety timeout of 0 no longer fires the first-response notice at once

---

## [1.13.4] - 2026-12-14

### Added
- Push notices with an optional description (title max 120 chars, description max 1000): toast and bell show the first paragraph on up to 2 lines, clicking opens a modal with the full text, service-level icon and date
- Push service levels info, success, warning and critical (critical maps to the error toast; unknown levels render as info)
- Notification bell: "Dismiss all" in the header, per-row "Dismiss" and "Mark unread"/"Mark read" toggles, and highlighted unread rows (dot, semibold title, accent background) that stay unread until opened or marked read

### Changed
- Workspace snapshot save rejection names both writers in the error
- Info and success toasts announce as status instead of alert

### Fixed
- Empty slash palette no longer swallows Enter: it closes and the next keystroke reopens it on a match
- /btw side-request errors no longer promise an automatic retry or compaction
- Apple FM shutdown re-verifies a re-owned pid is still fm before SIGTERM
- ACP attachments (PDFs, code, archives, uploaded images) reach CLI agents as resource_link blocks with absolute paths
- Cloud Sync asks for the passphrase when the account syncs but this device has none

---

## [1.13.2] - 2026-12-12

### Added
- Push channel for new releases: open clients keep a WebSocket to push.kora-ai.download (Cloudflare Durable Object); every release message triggers the normal manifest check after 0-10s of jitter; 6h poll remains as fallback
- In-app push notices on the shared push channel: persistent toast per notice id, shown once per client until expiry
- Notification bell in the title bar: unread badge and popover list of active push notices (newest first), removable one by one

### Fixed
- Updates: one manifest read per release with the push channel (the Worker sends the latest release on every connect, so reads are now deduplicated and skipped when already read)

---

## [1.13.1] - 2026-12-12

### Fixed
- Claude Code adapter download failed with "HTTP 404 Not Found": the adapter is now downloaded from the public release channel, and every release publishes it before shipping

---

## [1.12.1] - 2026-12-11

### Added
- Claude Code first-access setup wizard: one guided dialog for what is missing (CLI install or update, adapter download, login), opened from a "Configure" line in chat and in Settings → Claude Code
- Claude Code ACP adapter downloaded on first use and verified (sha256); no longer shipped as a bundle sidecar
- Next-prompt suggestions (ghost text, Tab/→ accept), recap line (※) and /btw side panel, with shared settings toggles
- Per-root peer-message inbox shared with the Kora CLI (W1): JSONL frames, delivered/queued/deferred, offline buffer
- Quit confirmation dialog with the window close path (D21-D24); "Quit Kora"/"Exit" labels
- Projects panel in the Explorer: lists every project with sessions and bulk actions
- Color rail for projects (cmux-style preset colors)
- Window minimum size (960×600)

### Fixed
- ACP: next prompt waits for a cancelling turn; early Stop cancels
- Projects: New Project shows why the save failed; model field fits
- Sync: a tombstone wins over a push; device id bound to its root
- Claude Code: ACP usage_update window reported as-is, not capped at 200k
- UI: center dialogs without translate so WebKit stops blurring them

---

## [1.12.0] - 2026-12-09

### Added
- Claude Code, OpenCode 2.x and Devin as first-class ACP agents: selectable from the model picker with their own login, usable in chat and Quick Chat; Kora drives them over ACP and shows text, reasoning, tools, plans and permission requests in the usual UI
- Inline sidekick card at the delegate call site (Orbit icon, model name, text/reasoning/tools)
- Command palette (⌘K/Ctrl+K): search settings, run menu commands, Recent items; many entries act directly (themes, Token Engine modes, switches, buttons)
- i18n infrastructure (i18next, English text as keys, interface language setting); Italian UI for settings, sidebar, shortcuts, palette, errors and toasts (dev builds)
- Read-only Kora default permission rules section in the Allow tab
- Language selector in dev builds
- Kora delegate tools allowed by default; OpenCode execute and Devin rule mapping
- A CLI main model (Claude Code, OpenCode, Devin) can delegate to the session's HTTP sidekick via a local delegate tool (loopback only, per-session token), allowed by default and overridable with permission rules

### Changed
- Settings: palette inline in the content area; palette entries act directly
- Platform themes apply directly from the palette
- OpenCode 2.x via ACP (login status, effort option, no native duplicates); OpenCode HTTP Zen/Go card removed (use the Models.dev catalog)
- Claude Code runs through claude-agent-acp on the shared ACP session core
- Devin permission requests routed through Kora rules
- Web chat: no implicit Kora Flash, Stop vs Denied, all denials reported as Denied
- Windows parity: permission paths, PowerShell UTF-8, no implicit model, EOL/BOM diffs, tool approval states
- Sidekick speaker shows the model only with the Orbit icon; sidekick permission card shows the Orbit icon and model only
- Dropped the extra sidekick spinner (glow and "working…" remain)
- Dropped the Claude Code reference from Permissions texts
- Simplified /permissions panel: "Permetti" wording, Stopped/Denied for every path; wider fixed-height modal
- Kora requests no longer carry custom session headers; global rules scoped to OpenCode providers
- Awaiting approval visible and immediate; honest Destructive label; stop/deny are not errors; orphan session on project delete
- PowerShell command on its own line after the UTF-8 prelude
- Delete Project without wiping flushes pending writes and drops later saves
- A background child holding the pipes no longer blocks a command (2s output delay)
- Stop kills the running command and its children
- Clef in Auto no longer rejects every delegation to Devin

### Fixed
- Empty Devin turns with Devin CLI 3000.16.16+ (timestamp marker on live replies dropped as history) for main model and sidekick
- Haiku sidekick re-executes instead of answering from memory on a second delegation
- Provider group chevron collapse during search
- Windows: CLI providers detection and turn start
- PowerShell command quoting on Windows
- ACP: cancel out-of-turn permission requests

### Removed
- OpenCode HTTP "Zen/Go" provider card (use the Models.dev catalog)
- Extra sidekick spinner

---

## [1.11.2] - 2026-12-05

### Changed
- CLI providers (OpenCode, Devin, Claude Code) can be selected and run in Quick Chat: each chat's CLI works in its own empty folder under the storage root (quick-chats/<chat id>), removed when the chat is permanently deleted; HTTP providers keep the attached-folder scoping. A CLI that is installed and logged in counts as a configured provider at first launch (no setup wizard), and with no other provider and no previous selection it is preselected with its default model in Quick Chat and New project
- Clef decision cards are titled "Clef Flash" and use short English status lines (skill chosen, mode, fallback reason) instead of long Italian sentences
- With a sidekick bound, the composer highlights the chip of the model currently working (lead or sidekick) during a turn
- Vision is the only model capability shown in settings and is editable per model; Kora Flash sends images (vision on by default)
- CLI Discovered Models list (OpenCode, Devin): each model shows its id under the name, so same-named models from different providers can be told apart; Enable all / Disable all act on the filtered models

### Fixed
- Kora requests no longer carry custom session headers: a global x-opencode-session rule made the webview's CORS preflight fail ("Load failed") on every Kora turn; such global rules are now scoped to OpenCode providers, and a request blocked before reaching the server shows a readable error

---

## [1.11.1] - 2026-12-04

### Added
- Optional default model in New project: a searchable model picker, never preselected, sets the project default and the first session's pair; with no provider configured it links to provider settings
- Filter and Enable all / Disable all in the Models.dev catalog model list, reusing the shared model toggles
- Three-way merge of the session section on save, adopting session metadata written by another client

### Changed
- Quick Chat is enabled in release builds; the first-run wizard still opens on a fresh install with no provider and is reduced to connection → project (Kora cloud restore only when Kora is connected)
- Searchable initial model picker in onboarding; Quick Chat and unset sessions with no provider show a Connect a provider prompt instead of an empty selector

### Fixed
- Windows: CLI providers (Devin, OpenCode, Claude Code) were always detected as missing and OpenCode/Claude Code turns could not start, because the cmd.exe command line was quoted in a way cmd.exe does not understand
- First-run wizard never opened on a fresh install (Claude Code CLI counted as a configured provider)
- Project names derived from Windows paths (backslash separators)
- Session persistence: persisted merge base across restarts, deletes queued behind in-flight saves, desktop removals kept when the merge base is unknown, lost desktop writes recovered
- Fusion: sidekick summary cache key, interrupted sidekick turns kept without unmatched tool calls, Clef excerpt and gate badge anchoring, lead low-context flag restored after delegation

---

## [1.11.0] - 2026-11-23

### Added
- Quick Chats sidebar section reusing the normal session lifecycle without project actions: the first accepted send materializes the session atomically and unsent drafts never enter the canonical workspace, with Quick Chat pairs exempt from legacy model fallback
- Scope quick chat tool execution to its attached roots: the quick-chat tool context is authoritative and caller overrides cannot widen it, a missing root fails closed instead of falling back to the home directory, exec routes that cannot enforce file scope refuse before spawning, and Quick Chat never auto-spawns background runners

---

## [1.10.4] - 2026-11-20

### Fixed
- Skip malformed persisted image parts on session restore instead of throwing: truncated or undecodable data URLs are dropped (file attachments degrade to a text note) instead of escaping a passive effect and unmounting the root to a black screen
- Keep the model selector usable without an active provider: render it whenever providers are configured, fall back to the first configured provider with a "Choose a model" label, and gate EffortSelector, TemperatureBadge and SidekickSlot on a valid selection

---

## [1.10.3] - 2026-11-16

### Added
- Per-model "Supports images" override in provider settings, keyed by model ID and winning over provider capability detection
- Chronological history media budget (8 MiB trigger → 5 MiB target, 100→80 items) replacing dropped images with an [Image omitted] placeholder, so the cut only moves at trigger crossings and prompt caches stay stable
- Three-state CLI provider status in Settings (ready / unauthenticated / missing) driven by concurrent install and auth probes (--version exit 0, claude auth status, devin auth status) refreshed on every Settings open, with the login command surfaced on amber; OpenCode reports ready without auth
- Composer banner warning when Devin image support is still unknown, pointing at the per-model override instead of failing the turn

### Changed
- Detect git rebase/merge state by resolving git rev-parse --git-path first and testing the directory in a second command, since $(...) is rejected by execute_command
- Rename files in the tree through the move_file IPC instead of mv

### Fixed
- Match the Devin "Check Auth Status" regex correctly so "Not logged in." no longer reads as authenticated
- Close the PowerShell quoting breakout in the git client (x';calc;') by moving to the shared quoter
- Strip images on Devin turns with unknown capability with a warning instead of failing hard, with the per-model override able to force them
- Keep image attachment handlers current through a turn ref so file-pick and drop see the live model, provider and turn budget instead of stale closures

---

## [1.10.2] - 2026-11-11

### Changed
- Drop the sidebar streaming footer bar and the chat-driven Running/Ready badges; TurnWorkingIndicator already covers turn activity
- Remove the plan-mode autoswitch guardrail: a destructive tool call without an approved plan falls back to the standard Allow/Cancel confirmation
- Skip dirty or 413-skipped sessions on sync pull without advancing the checkpoint, consistent with the tombstone branch

### Fixed
- Implement the move_file/copy_file/copy_directory/get_system_info commands the frontend already invoked (symlink destinations rejected, create_new semantics)
- Quarantine corrupt workspace snapshots as <stem>.corrupt-<ms>.json and surface them through a boot toast instead of failing the save
- Map non-verdict Kora key responses to unknown and show a 403 Account blocked as a blocked state rather than an invalid key
- Notify only running tasks on Telegram restart and await the previous task before starting the new one

---

## [1.10.1] - 2026-11-10

### Added
- Sync sessions desktop↔web over a WebCrypto port of the sync crypto (PBKDF2-SHA512-600k + AES-256-GCM + gzip, KAT-verified) and a /sync client with desktop-parity checkpoint and ownership semantics; the web sidebar groups sessions by origin device and renders foreign ones read-only
- Surface web-born sessions on desktop inside an immutable Cloud Chat project (cloud icon; no rename, delete, new session, folder ops or drag in/out) with close-only semantics: closed ids persist, pulls skip them, and reopening fetches the freshest blob on demand
- Offer Flash plus every pro model advertised by /api/pricing in the web model selector, persisted on the session and synced back to desktop
- Add Mode (Ask/Plan/Debug/Build) and Optimization (Auto/Eco/Balanced/Quality) dropdowns on web that steer the system prompt and history window and round-trip to the desktop session file
- Apply synced session header rules to web inference calls with desktop-parity {{uuid4}}/{{session_id}} expansion and persisted uuid4 values
- Show the app version in the Windows NSIS installer window title
- Offer remember-on-this-browser for the web sync passphrase so sync stays on across reloads, and show real sync stages (Registering device, Pushing n/m, Pulling) on the setup buttons

### Changed
- Regroup the web sidebar under a per-device left rail and drop per-row cloud icons; the recovery phrase now persists by default with Disconnect as the escape hatch
- Hide the desktop turn-marker rail on web where it rendered as an unreadable tick column

### Fixed
- Probe CLI providers strictly on Windows (exit 0 required, not just != 9009) and drive the Settings availability dot from the real probe, eliminating ghost providers from leftover .cmd shims
- Render tooltips as dark popovers () instead of inverted near-white pills on dark themes
- Fix sync setup/join dead ends: run sync_now inline so the device registers, clear the manual-off flag so re-setup completes after sync was disabled, and notify the app hook so the indicator and config pushes re-enable
- Seed the config blob on an empty server when the device holds configured providers, fixing the fresh-desktop/empty-server deadlock that left BYOK invisible on web
- Bound web sync fetches (pull 3 min, others 30 s) so a hung request no longer leaves syncing=true forever
- Keep session deletion desktop-only on web (delete affordance removed, stale tombstone queue purged) and re-prompt the passphrase when every pulled blob fails to decrypt instead of bricking sync
- Advance pull checkpoints only on successful apply so a failed decrypt retries instead of tombstoning the session on every future pull
- Emit no-eligible-skills when a Clef mode shortlist is empty so older servers stop 400-retrying a contract they cannot answer, and drop a duplicated description key that broke the production tsc build

---

## [1.9.0] - 2026-11-01

### Added
- Export any generated card to a standalone HTML file with inlined app stylesheets and theme classes from a button rendered below the card

### Changed
- Render backtick inline code with the per-theme accent hue (tinted background + accent text) instead of flat grey

### Fixed
- Reject Select/RadioGroup specs with fewer than two concrete options so the model retries instead of rendering a placeholder control, and default generated buttons to w-fit
- Synthesize a Text child from container content props and lift inline child objects into the elements map so generated cards no longer render empty sections
- Strip the typography plugin's literal backtick pseudo-elements on inline code so they no longer show as stray marks on the accent pill
- Publish Windows installer signatures and update manifests from the release job so the in-app updater works on Windows

---

## [1.8.6] - 2026-11-01

### Changed
- Classify the Flash exhausted-allowance stream error as kora-quota-exhausted and render it with the window, € range, reopening time and wallet-cycle hint instead of the raw provider frame, without inventing windows or euros when the payload is partial

---

## [1.8.5] - 2026-10-31

### Added
- Show a working indicator above the composer during active turns, with a shimmering label and a live elapsed timer anchored to the turn start so the clock survives panel remounts on sessions running in background
- Offer eight selectable indicator glyphs (arc, spokes, orbit, pinwheel, sweep, track, flip, dots) shared between the composer and the settings preview

---

## [1.8.4] - 2026-10-30

### Fixed
- Fall back to a direct request whenever the proxy health check does not answer, never resend a proxied request that failed before any response, and resend a proxy-produced 404 that was never forwarded, so an older toonarrow without the /_via/ route no longer stops the chat

---

## [1.8.3] - 2026-10-25

### Added
- Vet each Auto-mode delegate call through Clef instead of routing the whole turn up front, so the turn always starts on the lead model and the sidekick is reached only on approval
- Stream the sidekick as a live speaker message from its own activity store, with the overlay rendering local-only progress and the chat committing the final entry

### Changed
- Cap asking tools to one pending card per session, auto-resolving a second ask, confirmation or plan as superseded instead of stacking near-duplicate cards
- Remove whole-turn Auto routing now that every delegation is vetted individually, dropping the separate auto-run and fusion synthesis path

### Fixed
- Exempt blocking delegations from the stall watchdog so a long sidekick hand-off is not mistaken for a stalled turn

---

## [1.8.2] - 2026-10-22

### Changed
- Let the diff renderer own the side-by-side decision, so compact tool chips always stack input and output instead of measuring their own container width
- Register the per-turn delegate tool in the keyed tool context and extend the coverage test to fail when any tool declaring a context schema is missing

### Fixed
- Close the window on quit by bounding the workspace flush at three seconds and continuing when the flush fails, instead of staying open on an error or a hung save
- Fall back to a forced application exit when window destruction is denied, and grant the window destroy permission the close path needs

---

## [1.8.1] - 2026-10-13

### Added
- Add Fusion Auto, an opt-in "Auto with Clef" routing mode beside Manual, letting the bounded decision endpoint choose between the lead model and the sidekick on each HTTP turn while manual pairing, per-session routing preference and skill selection stay untouched
- Run an Auto turn with one guarded sidekick delegation per turn, preserving the sidekick report in the lead context and letting the lead model synthesize the final answer with tools disabled and no replayed delegation

### Changed
- Make provider catalog refresh a set-diff against the live models.dev feed, keeping enabled flags for surviving models, adding new entries disabled, and never touching manually added models
- Drop catalog-sourced models that disappeared upstream or are marked deprecated, and report the removed count in refresh stats and toasts instead of reading a removal-only sync as already up to date
- Preserve the Fusion sidekick report through context preparation instead of overwriting the main synthesis
- Append explicit final-phase instructions when the lead model synthesizes, so it stops imitating a tool call
- Route sidekick reasoning through the existing reasoning stream, keeping it a separate durable part instead of collecting fallback thinking text into the report

### Fixed
- Offer only supported sidekick models in the Fusion picker, disabling the Add Sidekick slot for a bound CLI model while keeping CLI providers selectable in the lead selector
- Render a neutral choose-sidekick placeholder for a saved legacy CLI pairing, dropping the pinned invalid option and the warning badge
- Replace a Fusion pairing with one atomic binding that preserves the routing preference and the sidekick context, and report an actionable unsupported-sidekick outcome instead of a generic unavailable-pairing failure
- Fall back to the standard Fusion path with no delegation when the decision endpoint is unavailable, the receipt is stale or the turn was stopped
- Restore the sidebar autofit from measured chat panel space instead of the composer width cap, so the expand button and automatic restore work again in fullscreen
- Limit the sidebar expand override to the current viewport, so window resizes resume autofit and a manually collapsed preference is preserved
- Show the skill and Fusion decision cards stacked on the same turn instead of one hiding the other

---

## [1.8.0] - 2026-10-12

### Added
- Add Clef Premium skill decisions, routing eligible automatic selections through a Kora-authenticated Workers AI endpoint with admin-managed No / Clef Flash / Clef scope selectors and no Cloudflare credential shipped in the client
- Add a turn-level Clef activity event with distinct pending, success, Stop and fallback states, reset at the next turn and never written into provider tool history
- Add joint complementary skill selection, evaluating up to 64 shortlisted candidates in one upstream request and loading only the relevant, deduplicated instruction bodies
- Add local metadata shortlisting for large skill catalogs, sending only the shortlisted candidates instead of the whole installed catalog, with explicit no-match and boundary-tie outcomes
- Add per-profile automatic instruction budgets (Eco 2/2000, Balanced 4/6000, Quality 8/12000 estimated tokens), bounded further by 5% of the model context window and 25% of remaining message headroom
- Add a shared yellow loaded-skill badge on assistant responses, visually distinct from the purple manual references and from real tool status

### Changed
- Bound each Clef request to 8000 turn characters, 64 multi-skill candidates (126 in legacy single-choice mode), 400-character descriptions and 120-character names, with a 10 s Desktop / 8 s server deadline and no automatic retry
- Distinguish an explicit no-skill decision from an uncertain or failed one, so a fallback reason stays visible instead of silently returning to standard loading
- Negotiate the legacy single-skill response format once when an older server replies invalid_decision, and never retry 503 or uncertain outcomes

### Fixed
- Keep the close button pinned to the tab edge when long file titles overflow the scrollable tab strip
- Strip the webview Origin from localhost model discovery, connection tests and provider calls, so local servers enforcing an Origin allow-list accept them
- Separate manual from model invocation eligibility, so a skill the model is not allowed to run is no longer offered or auto-loaded
- Stop substituting a different skill when the one explicitly requested is absent, disabled or otherwise unavailable

---

## [1.7.3] - 2026-10-05

### Added
- Add Fusion, a persistent lead/sidekick model pairing: the delegate tool runs a bounded sidekick turn that keeps its own context across delegations and restarts
- Surface Fusion in the composer with a sidekick picker pill, a busy indicator, and a compact delegation report card
- Gate Fusion behind a premium enable flag in Settings

### Changed
- Gate sync and mobile pairing on the server's premium entitlement instead of treating any valid kor_* key as proof of subscription
- Nudge the lead prompt toward delegation when a sidekick is bound
- Ship the Windows channel as an installer-only NSIS release and publish the OTA windows-x86_64 entry only when a signature exists

### Fixed
- Hide CLI providers whose binary is missing from the model selector instead of showing ghost entries
- Open settings with Cmd/Ctrl+, as a toggle rather than stacking a second overlay
- Disable spellcheck and autocorrect in settings search and filter inputs
- Convert UI messages to model messages for background task streams, which previously threw AI_InvalidPromptError on every invocation
- Keep open todos intact when a turn stops abnormally after producing text or tool results, and report the real stream error in the stop toast
- Report how far a stream got before an unexpected abort, distinguishing a never-delivered fetch from a mid-stream cut
- Apply terminal workflow status before cleanup, so a failing cleanup can no longer strand the composer in running
- Keep premium-gated settings unreadable on Windows/WebView2 by making the overlay scrim self-sufficient instead of relying on backdrop-filter

---

## [1.7.2] - 2026-09-24

### Added
- Collapse model-selector provider groups behind a chevron toggle, starting collapsed above five models with search bypass

### Fixed
- Stop the local step guard from hard-blocking turns on estimated context pressure — reduce by pruning messages and defer to the provider's overflow retry
- Scale default payload caps by model context window so large-context sessions no longer hit the fixed 2 MB preflight block
- Drain parked peer messages regardless of agent id so idle target sessions never leave the queued head invisible
- Keep the last three turns mounted and auto-expand underfull transcripts so older history stays reachable via scroll-up
- Snap the file-explorer width back on any non-explorer panel change, not just editor-class panels

---

## [1.7.0] - 2026-09-22

### Added
- Add the Claude Code CLI provider — one headless claude -p subprocess per turn with multi-turn resume, thinking/tool events, and Kora execution modes mapped to CLI permission modes
- Support multiple Claude Code accounts by scanning isolated ~/.claude* config dirs, with cross-dir session-resume recovery when a UUID belongs to another account
- Advertise the live Claude slash-command list from system.init in the palette instead of a curated fallback that drifts
- Turn "#" in the composer into a same-project session mention picker that resolves to peer-message directives at submit time
- Auto-launch queued peer messages on idle sessions and relay the target session's reply back to the sender without reply loops
- Recover mobile relay pairing resiliently — capped reconnect backoff, zombie-socket probes, wake-on-visible reconnects, and bounded pending queues
- Prevent system sleep while mobile pairing is active via an idempotent OS keepawake guard released on stop or exit

### Changed
- Unify tool-approval decisions in a single policy — telegram denials first, mode-driven auto-approve for build and debug, one classification point for every tool call

### Fixed
- Apply mid-turn execution-mode switches to the running permission gate so "Switch to Build & Allow" stops re-opening prompts on every destructive call
- Make the telegram tool denial unconditional — build, debug, and plan sessions previously executed destructive calls anyway
- Deliver parked peer messages without poisoning idle sessions with bogus "interrupted" system notes from stale interrupt machinery
- Keep sessions with pending peer replies mounted in the background so parked messages drain even when their chat tab is closed
- Keep Cargo.toml's crate version synchronized with app version bumps, ending the drift that left the crate at 0.20.1

---

## [1.6.9] - 2026-09-21

### Added
- Filter disk recovery candidates by title, project, or session ID in the recovery dialog

### Changed
- Keep long reasoning streams fluid with append-only incremental formatting and a bounded live step window that never truncates text
- Derive lazy-visible message indexes from suffix offsets instead of scanning the message list on every render
- Unmount disclosure content on close so collapsed reasoning and tool sections release their DOM

---

## [1.6.8] - 2026-09-20

### Added
- Open external markdown links in the OS browser via Cmd/Ctrl+click

### Changed
- Render all markdown through Streamdown's official path so streaming and completed passes share a single code-block renderer

---

## [1.6.7] - 2026-09-19

### Added
- Search sessions by title in the sidebar and label the status-dot filter bar
- Make auto-compaction engine-first with model-generated summaries on every path, mode-aware actionable margins (eco/balanced/quality), and extractive notes only as a marked fallback
- Make the root-scoped workspace snapshot the sole authority for projects, folders, and sessions, with validated envelopes, rotated backups, revision-checked saves, and a boot gate for conflicts

### Changed
- Pin com.kora.desktop as the explicit release identity so release and dev builds stay isolated without config rewriting
- Mount collapsed reasoning and grouped tool rows only on first open, keeping unopened disclosure content out of the DOM

### Fixed
- Break goal-mode summary loops with terminal unverifiable/blocked verdicts and no-progress stall detection on evidence-free evaluations
- Clamp oversized persisted tool-result payloads on transcript load and self-heal the session file on the next save
- Suspend the deploy suite TUI while the local installer owns the terminal, ending terminal corruption after local installs

---

## [1.6.6] - 2026-09-18

### Added
- Mirror desktop-queued turns on the mobile remote with remove, send-now, and clear controls
- Match the mobile remote sidebar exactly to desktop project and session visibility
- Filter sessions by status dot in the sidebar

### Changed
- Bound the message cache and debounce workspace mirror writes to sustain long sessions
- Give the goal evaluator full evidence with uncapped output

### Fixed
- Enforce one storage root per build profile with a root-scoped single-instance lock so concurrent instances can no longer overwrite the shared workspace
- Flush the workspace mirror on page hide so the latest state survives quick quits
- Merge windowed saves into session transcripts instead of overwriting the head, stopping silent data loss on long sessions
- Heal sessions orphaned by deleted custom providers back into the workspace
- Re-attach orphaned sessions to the first same-provider model when their model disappears
- Keep disabled dynamic models listed as off switches on catalog refresh instead of an empty management list
- Stop refresh from re-enabling disabled models in the model selector
- Repair orphaned tool-call/tool-result pairs before provider calls
- Drop redundant asking cards, duplicated turn text, and stale-step fallback bubbles
- Suppress the stale cancelled CLI terminal after a steer and clear CLI handles by turn identity
- Surface raw provider error text in empty-response classification
- Propagate executor rejection messages verbatim so the model can self-correct
- Resolve script interpreters through the expanded PATH and pass it to child processes
- Keep the context ring actionable and preserve compaction pressure across turn-start invalidation
- Let the goal evaluator survive reasoning models and show the real failure cause
- Keep the todo addendum closable on terminal lists with failures and halve its max height
- Anchor picked-up todos at the top of the addendum and key auto-scroll reset on task identity

---

## [1.6.2] - 2026-09-07

### Added
- Add configurable platform session headers with static values, per-session UUIDs, and session identifiers across supported HTTP providers
- Add concise progress narration for long-running tool workflows when the agent would otherwise remain silent
- Rewrite Cloud Sync around the device-ownership model — one originating device per session, deferred caches on other devices, and no silent forks
- Add a real Cloud Sync on/off switch — "off" finally means off
- Stamp sessions with their originating device and badge cloud-owned sessions in the sidebar
- Add a v3 full-backup config payload with per-category merge and continuous config push
- Surface skipped sync sessions with size and retry actions, and add full cloud backup download
- Propagate session deletions across devices and clean up existing fork duplicates
- Switch STE optimization mode from the phone remote with live two-way sync
- Surface Devin plan updates as todo snapshots in the app

### Changed
- Open compact context details on hover while keeping click-to-pin behavior
- Move the STE optimization mode pill from the sidebar footer to the composer, beside the execution mode pill
- Unify code highlighting on a shared shiki engine tokenizing in a Web worker, covering streaming, the markdown viewer, and syntax blocks
- Remove the alarming amber/red thinking meter now that narration covers silence
- Carry the goal condition, app todo view, and turn-start reconciliation into CLI harness turns

### Fixed
- Preserve stable workflow identity across CLI queue handoffs so subsequent turns are not left blocked
- Keep Cloud Sync setup, join, and config push working through keychain failures without shipping degraded backups
- Create the sessions directory before the first cloud pull write on fresh machines
- Fork cross-device sessions only on real divergence, ending the duplicate storm
- Make "delete all sync data" clear the workspace list, not just files and server rows
- Keep the sync indicator from re-greening after Cloud Sync is turned off, wiped, or restarted
- Report Cloud Sync status from local truth and run a best-effort final sync on quit
- Guard markdown rendering against crashes on very large documents
- Make the OTA installer work on Macs without Command Line Tools
- Show an actionable message when the local context safety guard blocks a provider request
- Keep the previous context usage visible on the phone while a turn is in flight
- Raise the remote per-message text cap to 64K so long CLI reports are not clipped

---

## [1.6.0] - 2026-09-03

### Added
- Add QR-based realtime mobile pairing with a responsive browser remote and six-hour room recovery
- Add live mirroring of provider, model, mode, and context usage changes from the desktop to the remote view
- Add bidirectional execution mode switching between the remote composer and the desktop session
- Add a context usage ring to the remote header mirroring the desktop indicator
- Add remote session switching, new-session actions, and provider/model selection
- Add mobile transcript navigation with global turn numbering and on-demand bounded history
- Add a reasoning-safe mobile stream projection that keeps native reasoning out of the remote transcript
- Add automatic remote bundle refresh through QR URL versioning
- Add Devin as a CLI coding provider driven over the Agent Client Protocol with reasoning visibility
- Add Devin slash commands to the skill palette, curated from the harness-advertised command set
- Add per-model context windows and output limits to the Devin dynamic catalog
- Add token and context metering for CLI provider turns through the shared metering path
- Add curated CLI Discovered Models management to the settings tab
- Add a fulltext filter to the provider model toggles
- Add structured slash-command support for OpenCode

### Changed
- Upgrade Streamdown to 2.6.0 and adopt its official serialized staged-reveal implementation
- Keep the relay URL fixed to the production relay in release builds, with LAN autodiscovery in development
- Keep disabled CLI models out of the model selector
- Align DESKTOP prompt sheets with the active provider lineup and current Git Workspace Panel terminology
- Drop the redundant Auto prefix from the mode pill label

### Fixed
- Preserve staged-reveal animation through the 600 ms drain grace before swapping to completed rendering
- Preserve assistant answer text after trusted native reasoning boundaries
- Show configured custom provider names in the mobile remote view
- Restore sharp rendering for the QR pairing dialog
- Use stable per-stream message identifiers to prevent remote assistant bubbles from being overwritten
- Mirror the desktop session list one-to-one in the remote session drawer
- Keep remote traffic within the relay payload limit when large model catalogs are configured
- Recover Devin conversations transparently when the harness session is missing on resume
- Apply model switches made mid-conversation on Devin sessions
- Report Devin token usage correctly instead of recording zero measurements
- Render Devin file edits as inline diffs and keep tool results retained
- Skip Kora-side compaction on CLI sessions whose harness manages its own context
- Keep CLI tool identities out of HTTP provider replays
- Stop recursive file listings and batch file reads from flooding the context
- Preserve tool-only turns that end in stream errors
- Trim oversized payloads before applying the local hard block

### Security
- Authenticate desktop realtime relay joins with the configured bearer token

---

## [1.5.4] - 2026-08-14

### Fixed
- Apply emergency payload compaction when it reduces bytes even if token savings cannot be estimated
- Keep stale context usage visible after a model or provider switch instead of hiding the context indicator
- Restore character-level streaming animation for short responses with a non-animated fallback for large messages

---

## [1.5.2] - 2026-08-06

### Fixed
- Use provider-reported final-step usage as the only persisted context measurement, fencing stale turns across session, payload, and telemetry stores
- Preserve open todos when steering queued messages so the replacement turn reconciles work instead of marking it failed
- Stop repeated todo continuation summaries by continuing the original task without interim recaps and halting on no-progress iterations
- Route manual compaction through the canonical generation-parameter builder, preserving temperature precedence and stripping unsupported empty values

---

## [1.5.0] - 2026-08-05

### Added
- Add persistent autonomous Goal Mode with bounded post-turn evaluation and safe continuation
- Add the master toolbar to the native title bar
- Record per-request context composition across messages, prompts, tools, skills, and metadata

### Changed
- Add inline /ask, /plan, /debug, and /build commands with immediate mode switching
- Represent /goal as a removable composer chip while preserving its condition text
- Show context composition and weighted cache hit rates in the context indicator at every viewport width

### Fixed
- Keep shell, scripts, Git, system tools, and relative paths local by default unless a remote project directory is explicit

---

## [1.4.13] - 2026-08-03

### Added
- Add working-tree diffs to the editor file toggle and GitPanel compact view with a virtual uncommitted node
- Cache provider capability metadata with TTL and stateless resolver fallback

### Fixed
- Pair tool-call and tool-result chronologically to prevent provider 400s from orphaned persisted results

---

## [1.4.12] - 2026-07-31

### Changed
- Remove redundant status badges from todo rows — icons and styling keep task state clear

### Fixed
- Publish GitHub releases even when version-specific public notes are missing — safe English fallback, non-blocking

---

## [1.4.11] - 2026-07-31

### Added
- Controlli operativi per agente e per todo nell'addendum: stop del singolo agente, stop all, clear completati/falliti e clear all, con icone e tooltip dedicati

### Changed
- Send-now della coda reso atomico e session-safe — il messaggio viene rimosso dallo store autorevole prima dell'interruzione del turno e il dispatch resta sincrono per evitare consegne cross-session
- Cleanup del turno precedente (todo completati e flag auto-spawn) spostato all'avvio effettivo del provider — messaggi solo accodati o rifiutati non alterano più lo stato del turno in corso

---

## [1.4.9] - 2026-07-30

### Added
- Addendum operativo come overlay sopra la chat con padding dinamico misurato tramite ResizeObserver; MessageScrollerButton spostato sopra l'overlay
- Riepilogo verde con check "N/N completed" nell'header dell'addendum quando tutti i Todo sono completati

### Changed
- Badge "Completed" rimossi dalle singole righe Todo completate — il check e il testo barrato sono sufficienti come indicazione visiva
- Rimossa la riga Close con divider e padding dall'addendum — il riepilogo "N/N completed" funge da controllo di collapse

---

## [1.4.8] - 2026-07-30

### Added
- Ridisegnate le righe sessione strette con azioni su riga separata sotto 320px — lo stato compatto del ResizeObserver preserva titolo e metadati non compressi

### Changed
- Timestamp dei messaggi utente formattati in dd/MM/yyyy HH:mm con locale italiana — timestamp dei messaggi di sistema rimasti invariati

---

## [1.4.6] - 2026-07-29

### Added
- Riconoscimento e normalizzazione automatica della temperatura minima a 1.0 per tutti i modelli della famiglia Kimi, indipendentemente dal provider

---

## [1.4.3] - 2026-07-29

### Added
- Discovery dinamico dei modelli ByteDance ModelArk con persistenza catalogo, toggle per-modello e Test Connection live nelle impostazioni provider

### Fixed
- Skill attive di sessione ora visibili nel composer dopo l'invio e dopo remount del pannello, con possibilità di rimozione singola (X) o massiva (Clear all) per i turni successivi
- Aggiunta di una nuova skill non esclude più quelle già attive dal sistema prompt del turno corrente
- Contatore turni ripristinato dal valore persisted al remount, evitando degradazione STE in eco/balanced su riapertura sessione
- Lettura metadata modelli custom dai provider built-in

---

## [1.4.2] - 2026-07-28

### Added
- Inline fuzzy @ mentions: Tab sfoglia le directory, Enter conferma, il path raw resta nel testo del messaggio mentre la bolla utente mostra un chip compatto richiudibile
- Guida fissa Tab to browse · Enter to confirm sopra i risultati del menù a tendina
- Hover sul chip mention mostra il path completo in un tooltip; click ripristina la mention nel composer e riapre la ricerca fuzzy

### Fixed
- Percorsi con spazi ora quotati con doppi apici nel composer per evitare tokenizzazione errata
- Contesto di browsing stale cancellato alla pressione di Escape o cambio manuale della mention
- Percorsi remoti ripristinati al corretto root remoto invece del path assoluto locale

---

## [1.4.1] - 2026-07-28

### Fixed
- Estesa la ricerca fuzzy delle mention a tutte le folder locali con fan-out parallelo e guardia contro risultati obsoleti, preservato il fallback legacy su singola cartella

---

## [1.4.0] - 2026-07-27

### Added
- **Queue automation** — advance queued messages automatically after each completed turn

---

## [1.3.5] - 2026-07-27

### Added
- **Provider catalog reliability** — improve provider catalog reliability
- **Compact inline file references** — render file paths as compact chips inside chat messages
- **Unified context references and navigation** — single consistent pattern for file/line references across chat and editor
- **Deferred restart update flow** — 3-choice update modal with dismiss checkbox, progress, and phased install
- **First-response timeout UX** — non-blocking 6s toast warning at 3min (remote) / 5min (localhost) instead of abort; safety 10min hard cutoff preserved
- **Composer constrained layouts** — adapt composer UI to constrained layout contexts for better responsiveness
- **Opt-in anonymous desktop activation metrics** — lightweight usage telemetry for product decisions
- **Automatic context optimization** — adapt optimization to the active model and conversation size
- **Public release channel** — make application downloads and update manifests available from the public release channel
- **Apple credential settings** — configure Apple credentials from the app settings

### Fixed
- **Update modal action leak** — keep update actions inside modal, prevent click-through to underlying UI
- **Streaming and session handling hardening** — guard against race conditions in stream lifecycle and session state transitions
- **Todo state isolation** — isolate task state and execution by session, preventing cross-session todo contamination
- **OTA verification smoke gate** — mark latest verification as deploy smoke to catch broken releases
- **Token engine auto mode alignment** — context-aware auto mode correctly falls back when context window is insufficient
- **GitHub auth check** — use gh repo view instead of gh auth status --repo for reliable auth verification

### Changed
- **Defer markdown rendering until stream completion** — avoid per-token re-render during active streaming; reduces jank in long responses
- **Stream markdown in frame-aligned blocks** — batch markdown updates to animation frames for smoother rendering
- **Inline context window builder** — remove indirection layer for context window calculations

---

## [1.1.7] - 2026-07-17

### Added
- Normalize attachment chips and add collapsible file activity summary
- Selective clear of completed or failed todo items with human-readable labels

### Changed
- Lazy-load heavy component chunks
- Replace busy-wait loop with reactive effect-based dispatch

---

## [1.1.6] - 2026-07-17

### Fixed
- Remove misleading "local" label from AI diagnostics (applies to every provider, not just local)

### Changed
- Replace scroll-intent state with ref callback to avoid re-render on wheel
- Early return for inactive sessions to avoid hidden tree reconciliation
- Add exhaustiveness guards to switch statements across 4 modules

---

## [1.1.5] - 2026-07-16

### Fixed
- Remove misleading "local" label from AI diagnostics (applies to every provider, not just local)

### Changed
- Replace scroll-intent state with ref callback to avoid re-render on wheel
- Early return for inactive sessions to avoid hidden tree reconciliation
- Add exhaustiveness guards to switch statements across 4 modules

---

## [1.1.4] - 2026-07-16

### Added
- Tier-aware image quality and resize logging
- Thread image resize options through file picker and drag-drop paths

### Fixed
- Prevent turn counter flicker during fast scroll
- Tool group disclosure respects always-closed during streaming
- Missing privacy tab branch with exhaustive switch

---

## [1.1.3] - 2026-07-16

### Added
- Persist account catalog, fix vision capability and reasoning effort parser
- Preserve images and file attachments through the session queue

### Fixed
- Isolate turn Stop/abort via monotonic epoch
- Turn-abort support types and store methods
- Integrate turn-abort support in stream lifecycle
- Reset stall counter on stream state clear
- Retry queue dispatch on ready with bounded wait and Stop guard

---

## [1.1.1] - 2026-07-15

### Added
- Recover orphaned session provider/model from project defaults

---

## [1.0.11] - 2026-07-14

### Added
- File context marker parsing and UI chip rendering

### Fixed
- Prevent dropdown menu close from reopening session row

---

## [1.0.10] - 2026-07-13

### Fixed
- Correct lipo verify_arch argument order in release workflow

---

## [1.0.9] - 2026-07-13

### Fixed
- Single-base64 pubkey and add preflight validation

---

## [1.0.8] - 2026-07-13

### Fixed
- Bash 3.2 compatible empty array expansion

### Changed
- Pause Windows from release matrix and manifest

---

## [1.0.7] - 2026-07-13

### Added
- 3-choice update modal with dismiss checkbox and progress
- Forward phase, progress, error and 3-choice actions
- Gate full-auto updater on signed GitHub release

### Changed
- Split publish from preview builds, ad-hoc + minisign OTA

---

## [1.0.6] - 2026-07-13

### Added
- --skip-build and --skip-local-install flags with local install support
- Context pressure forecast policy
- Local hard block with typed error classification
- Pre-stream and per-step hard guards
- Exclude local hard block from circuit breaker

---

## [1.0.5] - 2026-07-12

### Added
- Inline Kora key validation and pass provider/model to project

---

## [1.0.0] - 2026-07-06

### Added
- **Agentless Sessions** — complete sidebar UX overhaul and abort hardening
- First-run wizard + guided product tour with full app walkthrough
- Redesign operational extension with pointer-based drag-and-drop
- Turn predictor with improved prediction logic
- Todo step steering, tool approval policy, lifecycle hardening

### Fixed
- Separate release/dev icons and polish context mini-ring UX
- Stable turn-counter + scroll-to-end on session change
- Stabilize transcript jump-scroller with anchor offset, neighbor prefetch, and scroll guard
- Release jump-scroller anchor lock on manual wheel scroll
- Jump-scroll blank viewport after lazy layout settle
- Singleton tool calls collapsed by default
- Narrow TerminalPanel store subscription
- Allow spaces while renaming items
- Prevent markdown table columns collapsing
- Remove live projection gate wiring to restore chat rendering
- Settings migration panic on dev build startup
- Preserve release migration and v7 text deltas

### Changed
- Remove over-engineering across the entire codebase (~1,840 lines)
- Render operations inline in addendum bar
- Reduce over-engineering in stores, streaming, and engine
- Improve markdown table readability

---

## [0.21.2] - 2026-07-03

### Added
- Detached panel strip refactor, session title metadata, keyboard shortcuts tab
- Agentless Sessions with sidebar UX overhaul and abort hardening

### Fixed
- Criticalthinker findings: dedup session title, scoped subscription, real-offset clamp
- Track previously untracked required source files
- Restore session drag-and-drop and harden sidebar DnD UX
- Reposition sidebar tooltips to 'right' and theme-tint agent avatar in dark mode

### Changed
- Remove provider icon sizing indirection

---

## [0.21.1] - 2026-07-01

### Added
- Semantic group-header icons and command shimmer lifecycle
- Pin selected model at top of dropdown, show model first in trigger

### Fixed
- Flush tool groups only after text is sanitized
- Deferred PTY creation for terminal tabs to prevent duplicate zsh prompt
- Bottom padding to search input in dropdown
- Scroll to bottom on submit, simplify scroll architecture
- Preserve model metadata in reasoning-first assistant messages

### Changed
- Improve chat scroll behavior and remove dead remote explorer code

---

## [0.19.1] - 2026-06-26

### Added
- Auto-refresh skills when active folder changes + marketplace fixes
- Isolate dev and release builds
- Borderless code blocks, responsive grid, exec error detection

### Fixed
- Catch-all filter for non-text parts

---

## [0.16.2] - 2026-06-19

### Added
- Malformed tool-call args normalization framework
- Model capability badges editable with clickable toggles
- Rename Kora themes with display names (City, Slate, Anne, Morning)
- Alpine (Green) dark theme variant
- "Set current folder as root" button in file explorer
- Thinking Effort Selector + Provider Logos
- Telegram session sync with expand callback and workspace tools

### Fixed
- Replace Radix Select with CustomSelect to fix ~1800ms dropdown delay in release build
- Sync session lifecycle/visibility to bot, 6 bug fixes

---

## [0.16.1] - 2026-06-19

### Added
- "!" shell command prefix for direct command execution
- Refactor "!" to toggle-based shell mode with live visual feedback

---

## [0.15.0] - 2026-06-16

### Added
- Icon generation workflow + color logo in dashboard
- Native OS menu + event-bus bridge (073, waves 1–5)
- Cycle-mode + copy-session + external URLs (073, known-limitations)
- Todo-driven iteration (Cursor/Claude Code parity)
- Kora Purple theme and dropdown/select UI uniformation
- Progressive soft gate for command fan-out + misc fixes

### Fixed
- Reactive zoom live + theme radio sync + fullscreen xplat
- Theme radio — all 3 lit (default checked + menu.get non-recursive)
- Fix skills marketplace command + block command injection P1
- Resolve send-now race + interrupted tool render
- OOB compaction continuation prompt (soft variant)
- Symmetric global orphan filter for cross-message patterns
- Image token counting and bubble thumbnails
- Cross-session dispatch race, streaming guard UI, todo-continuation contract
- Unbalanced markdown table layouts + terminal always in selected folder
- Top-bar selector regressions
- Suppress false-positive integrity warning in plan mode
- Theme radio generic — supports kora-purple (and future themes)

### Changed
- UI component styling and asset updates

---

## [0.14.4] - 2026-06-15

### Added
- Shimmer + auto-scroll for thinking block
- Model refresh from models.dev for connected providers

### Fixed
- Resolve queue race condition, double cursor, and compaction UX
- Queue/todo/turn integration — dead code, memory leak, UX polish

---

## [0.13.2] - 2026-06-11

### Changed
- Clean up token bar compact button and status indicators

---

## [0.12.2] - 2026-06-02

### Added
- Accurate BPE token estimate via gpt-tokenizer (was byte heuristic)
- Remove virtualization, implement lazy message loading
- Detect consecutive same-role violations in quality checker

### Fixed
- Repair pre-existing test failures
- SessionList.test no longer hangs (lucide mock thenable trap)
- Align 5 pre-existing stale logic-test assertions with actual behavior
- Never show 'context pending' when a turn has run
- Conservative byte estimate (round up) + adversarial verification
- Proactive occupancy on reload + cleaner label
- Multiple bug fixes and session rename feature

### Changed
- Split 4 oversized system files into modules (parallel, API-preserving)
- Extract presentational subcomponents 2270 → 2130
- Extract pure helpers (interruption note, skill degradation, auto-compact predicate)
- Remove Factory Droid provider (rename shared CLI infra to cli_*)

---

## [0.11.5] - 2026-05-30

### Added
- Inline diffs in build mode + plan-to-build autoswitch fix
- Platform context usage tracking with session-level accounting
- Bulk-select rows in app log to copy just 1..N (not all)
- Session attention store with unit tests
- OS turn-completion notification helper
- Wire sidebar attention border, dashboard handlers, and chat completion trigger

### Fixed
- Atomic finalize of streaming messages on workflow-completed
- Token-window survival guard in payload preflight
- Honest+actionable context-overflow message (UC4)
- Absolute oversized-tool-result cap — survival beats recency
- Never strip compaction markers as synthetic — fixes irrecoverable session after Compact
- Show exact provider-reported tokens, drop the misleading ~
- Report 'before' as the REAL context, not the post-compression estimate
- Use the authoritative recorded input limit, not a registry default
- Don't overwrite provider usage with a pre-stream estimate
- Preserve partial text across a stall + log provider usage
- TokenUsage + Stall logs are info, not error
- Raise unknown-model output fallback 8192 → 32768
- Token meter denominator = full context window; output is the model's concern
- Meter fills with turn TOTAL (input+output); reclassify workflow log levels
- Distrust bogus provider total; derive it from input+output
- Skip reasoning-only assistant messages (was destroying sessions)
- Flag+repair reasoning-only messages; add converter payload guardrail
- Close reasoning on so the answer text is never lost (ROOT)
- Forced autocompaction actually reduces (no more no-op) + honest feedback
- Token-bound the forced-compaction recent window (proportional gain)
- Don't force compaction when usage is fixed system+tools overhead
- Universal content-based mitigation of reasoning leaked into the answer
- Contiguous-word mirror detection (no char threshold) — catches short leaks
- LIVE mirror suppression — leaked reasoning never appears on screen
- Re-arm live mirror guard per reasoning segment (multi-step leak)
- Normalize tool-call args so arguments serialize to valid JSON object (MiniMax 2013)
- Rules of Hooks violation + a11y label associations
- Reset watchdog on every raw stream event (swallowed deltas included)
- Measure container width via ResizeObserver for diff view switching
- Prevent UI collapse at 50-message threshold in virtualized view
- Scope proactive auto-compact by session id and add failure cooldown

### Changed
- Inject full project rules only on the first turn (compact outline after)
- Remove deprecated token dashboard and chart components
- Extract SettingsTab types, add file explorer store
- Add out-of-band compaction state primitive (1/3)
- Wire out-of-band state as authoritative (2/3)
- Remove 5 disabled providers (moonshot, minimax, qwen, zhipu, xiaomi)
- Session context number = exact provider usage (drop conservative-max)

---

## [0.11.1] - 2026-05-27

### Added
- Turn-start todo reconciliation, stream continuation, context-overflow diagnostics
- Empirical payload meter with pre-provider survival guard
- Session scanner & auto-repair for corrupted sessions
- Reasoning block quarantine in post-stream reconciliation

### Fixed
- Filter phantom turn-chain messages from exports
- Scope remote explorer to file browser project
- Session panel toolbar layout and repair cache invalidation
- Abort sync on 507, fix telegram config persistence and polling disable
- Persist attachment dismiss across auto-context repopulation

---

## [0.10.2] - 2026-05-22

### Added
- Bulk actions (export/archive/close/delete) to session list
- Extend emoji replacement to all LLM-produced emoji with fallback stripping
- Align skill activation with Agent Skills standard, real-time chips + forced eval
- Color swatch preview for hex codes in LLM responses
- Markdown preview toggle with code/preview modes inside editor panel
- Premium gating per settings section + cascade disable
- 3-layer compaction architecture with predictive + emergency layers
- 3-layer compaction with context overflow death spiral fix
- Sanitize invisible chars in reasoning + auto-continue banner + edit badge

### Fixed
- Harden mode-switch tools with mode guards, fix session leak, DRY factory
- Prevent turn-chain re-creation loop that destroys sessions
- Prevent unwanted chain creation when model only adds pending todos
- Add third-layer defense-in-depth against turn-chain re-creation
- Remove reasoning breakthrough detection and never promote reasoning to text

### Changed
- Deprecate community providers and overhaul settings UI

---

## [0.9.6] - 2026-05-17

### Added
- Smooth FAB transition with cubic-bezier easing
- Auto-scroll to active step on step change
- Show up-one-level button in local mode too
- Unattended mode core (store, service, tool, hook)
- Unattended mode UI components
- Harden system prompt and add turn boundary summaries
- Todo integrity validation and auto-deactivation
- Enable reasoning/thinking on all providers, fix build mode streaming
- Suggest Prompt button to agent create/edit modal
- Reasoning Guard (CoT Meter) + accumulated fixes

### Changed
- Reverse session-shimmer direction to left-to-right
- Square FAB positioned above input area with smooth fade

---

## [0.9.3] - 2026-05-09

### Added
- Auto-configure and immediate sync trigger
- Keychain passphrase persistence and Kora key binding
- Verify extension, fix MiniMax reasoning-only response
- Z.AI dual-mode (standard + coding plan), generalize mode selector UI
- Full-panel file drag-and-drop + PR review hardening
- Custom provider system with models.dev catalog integration
- Refine custom provider flow — model toggles in form, CORS bypass, null-safe access
- Project lifecycle management and improve quick chat, sync, and stall watchdog
- Migliora sync cloud con debug logging e purge sessioni orfane
- Aggiunge OTA auto-updater silenzioso
- Comprime testo incollato con badge + migliora rendering compaction
- "Set as root" context menu + preserve expanded state on refresh

### Changed
- Remove model and dimensions from embeddings request
- Replace dead plan mode types with sequentialthinking static tool
- Harden engine, fix deadlock, improve hybrid search UX

---

## [0.1.0] - 2026-04-18

### Added
- **Execution modes**: Ask, Plan, Debug, Build with permission gates
- **Git Flow Panel** — Phases 1–6
- Token engine UI, session improvements, editor enhancements
- **Telegram bot integration** with polling, commands, and notifications
- TL;DR generator for long responses
- On/off toggle and simplified notification format
- Session resume, disk persistence v2, and session management improvements
- **Dual theme system** and light mode for 40+ components
- Cloud sync UI and crypto tests
- Search, @mention fix, AI refresh wiring
- Todo-driven turn-by-turn workflow
- Quick Chat from Folder — handler, sidebar UI, wiring
- Cancel download for model download
- Phase 1 — install 17 primitives + playground
- Phase 2 — Suggestion pills + Shimmer (additive)
- Fuzzy/abbreviation matching for @ file search
- Enhanced system prompt with few-shot tool calling and component updates
- Exclude extensions from indexing
- Exclude patterns support folders and file suffixes
- Comprehensive syntax highlighting for all development languages in tool results
- Hybrid FTS5 + vector search with Reciprocal Rank Fusion
- Multi-source progress bar system to sidebar footer
- Hybrid search auto-load and sqlite-vec fixes
- Migrate ONNX inference from ort 2.0-rc.12 to tract-onnx
- Send button outline style + double-Esc to interrupt
- Render attached images as AI Elements inline chips
- Chips side-by-side + in-app lightbox for image expand
- Smooth expand/collapse for agent session list
- Emit OpenCode-style compaction report inline in chat
- Real per-layer savings + reactive analytics
- Manual /compact now mimics Claude Code / OpenCode handoff
- Opt-in checkbox to wipe session files on project/agent delete
- LLM-driven manual /compact with persistent message-log state
- ByteDance ModelArk provider with dual-mode support

### Fixed
- Strip thinking tags from TL;DR, resolve agent name from hierarchy
- Toggle stops all comms, TL;DR shows only summary, fix agent name regression
- Exclude test files from tsc compilation
- Remove NodeJS type dependencies from production code
- Suppress platform-conditional warnings on Windows
- Remove matrix reference from job-level if condition
- Restore dropdown UX in ModelSelector
- Fix stuck-open toggle, layout block, and invisible Shimmer text
- Auto-close ephemeral sessions + track message count
- ConfirmationView handoff + turn-chain resume/retry/skip dispatch
- Resolve scroll layout and stick-to-bottom flickering
- Improve scroll behavior and thinking indicator during AI streaming
- Smooth thinking indicator fade-out and end-of-turn scroll
- Add aria-label to icon-only buttons across 8 components
- Stop button fully finalizes turn + tool chips use AI Elements
- Tool chip width based on title, not content
- ToolOutput container gets p-2 padding, remove duplicate from renderers
- Processing indicator only shows during pre-processing (submitted)
- Processing indicator fades out smoothly, scrolls with content
- Bubble tail stays top-right, pointing at avatar
- Resizable sidebar with min-width from settings, X close works
- Check model status at cold start, not on-demand
- Auto-load model at cold start when assets are ready
- Critical review fixes — missing defaults, DRY consolidation
- Improve auto-scroll behavior during agent turn
- Improve auto-scroll behavior during streaming
- Sidebar coherence, git branch, destructive guards, layout enforce
- Align send button + token bar to AI Elements SDK
- Tree connector anchors to agent card on first session
- Inactive agent avatar — match contrast to active
- File explorer width clamp is bidirectional
- Close-explorer button fights stale-closure clamp
- Remove bidirectional width clamp from layout-change callback
- Align button heights to 32px textarea baseline
- No vertical-line stub past the L-bend on last session
- Clear "Loading model..." once backend reports loaded
- Log OnnxEmbedding::new errors before propagating
- Use fixed MAX_SEQ_LEN=512 — tract can't type Unsqueeze13 with symbols
- Subtitle slot — git branch shrinks to fit, ellipsis on overflow
- Drop "Warning:" prefix from double-Esc toast
- Drop notify macos_kqueue feature — backend panics
- Right edge of session rings was clipped against project card
- Align session right edges with agent card via border
- Clamp context-menu Y to viewport, add scroll fallback
- Right-click no longer opens the file
- Restore explorer width after the last editor panel closes
- Relax click guard — only block button 1/2, allow 0/undefined
- Always-visible X + solid-red Clear all, revert click guard
- Force-override the bundled theme variables with !important
- Also restore explorer width when the last terminal closes
- Also clamp explorer width when an editor panel is added
- Raise first-token + safety timeouts for long tool chains
- Honest toggles — compaction gate + prefix stability + output-opt gap
- Address all 4 P1+P2 findings + minor cleanups from critical review
- Roll cache hits + adaptive-params into "Tokens Saved"
- Manual /compact always clickable when callback is wired
- Post-compaction status badge no longer looks clickable
- Manual /compact summary now persists across turns
- Show post-compaction tokens, never touch chat history
- Block duplicate manual /compact reports
- "Recovered Sessions" stops resurrecting after deletion
- Resolve custom model IDs + summarise everything past the marker
- Dedup defense for re-emitted identical questions
- Add runner.os guard to platform-specific workflow steps

### Changed
- Remove deprecated AppRouter + DocView outline
- Remove dead workspace tool & provision docs/ prompt
- Remove two obsolete data and index files
- Lift and stabilise production custom instructions
- Eliminate date-fns, lodash, papaparse, recharts deps
- Remove sign-in fallback page component
- Move TooltipButton into generic component directory
- Remove context injection from chat panels and dashboard
- Remove Qdrant settings from UI tabs
- Remove ai-agents-sdk/provider dependency
- Remove version list component from updater tab
