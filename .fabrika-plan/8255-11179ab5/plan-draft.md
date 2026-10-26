## Plan (plan-epic)

### Summary

The registry is already the one catalogue: the shell's own rows are registered as spells (`apps/tuval/src/shell/commands/spells.ts` maps every `shellCommands` row to a `defineSpell` under the shell program's id), `help` / `spell list` / `spell describe` are spells (`apps/tuval/src/commands/core/`), and `SpellExecutor.execute(call, client)` (`apps/tuval/src/commands/executor.ts`) turns any `SpellCall` into a `SpellReply` with an error channel of `never`. What is missing is on the page side only, in two places: the live socket (`apps/tuval/src/shell/transport/wire.ts`) frames `Attach | Detach | Dispatch` and nothing carries a `SpellCall` up or a `SpellReply` down (that is https://github.com/kamp-us/phoenix/issues/8161, which this plan **supersedes** — child 1 is that work, scoped to this milestone); and the two doors — `readCommandLine` (`shell/commands/line.ts`) and `PaletteHost.tsx` — resolve against `shellCommands` alone and never see a `RegistryDescription`, because the page is never handed one.

The plan: one transport slice that gives the page the kernel's spell catalogue and a correlated call/reply pair over the socket it already holds (the same move the `registry` and `keys` frames made, ADR 0353 precedent); one pure slice that teaches the `:` line to fall through shell rows into the spell index; then two parallel surface slices (line, palette) that send the call and render the reply; then a proof over a real socket and the README made true. `protocol/messages.ts` and `commands/executor.ts` change in no child. No second dispatch is grown anywhere (ADR 0348 R1.3, R2.1).

### Problem & who has it

A person at the desk opens `<c-b> :`, types `help`, and is refused with `No command row is named "help".` — the verb never leaves `shell/commands/table.ts`. The same for `spell list`, `spell describe calc.eval`, and every program spell: the boot line's "27 spell(s) registered" is a count only an agent over `SpellBridge` can reach. `apps/tuval/README.md:180` says the opposite twice (`:help` lists every registered spell; calling one "is the same `SpellCall` message the command line sends"). Who has it: the founder demoing `@csirin/tuval-calc` (six `calc …` spells register and cannot be typed), and any page-side feature that must ask the kernel for anything — `page/session-list.ts` (#8101, epic #8070) is a fully tested half-bridge with no other end.

### What changes

- The shell socket gains three frames: `spell.call` (client → kernel, wrapping the protocol's `SpellCall`), `spell.reply` (kernel → client, wrapping `SpellReply`, correlated on `call.id`), and `spells` (kernel → client, the `RegistryDescription`, sent on open beside `registry`/`keys` and again on reload). `SpellExecutor` enters `serve`.
- `readCommandLine` resolves shell rows first, unchanged, then the spell index; its result gains a `Call` arm; an unknown verb's `didYouMean` ranges over both tables.
- `CommandLine.tsx` sends the call and renders the reply in the line. `PaletteHost.tsx` drops its `shellCommands`-derived index and its synthesised reply.
- A socket-level proof and the README paragraph.
- Not changed: `protocol/messages.ts`, `commands/executor.ts`, `commands/parse/*`, `shell/commands/table.ts` rows and `errors.ts` wording, `palette/*`.

### User stories

1. As a person at the desk, I want `:help` to list every registered spell with its path, arguments and description, and `help <path>` to describe one, so that I can discover what the box can do without reading the config.
2. As a person at the desk, I want to type `<program> <spell> …` on the `:` line and see that spell's result or its refusal in the line, so that a program's spells are usable by a human and not only by an agent.
3. As a person at the desk, I want my shell verbs (`window close`, `workspace next`, every key binding) to resolve first and with the wording they have today, so that muscle memory and compiled bindings are untouched.
4. As a person at the desk, I want a verb in neither table refused with the nearest spell path across both, so that a typo teaches me the name I meant.
5. As a person at the desk, I want the palette to offer spells beside shell rows, completed against the kernel's catalogue and answered by the kernel, so that discovery is the same at both doors.
6. As a page-side feature author (the session picker of #8101 / epic #8070 is the first), I want a `SpellCall` to reach the kernel over the live socket and its `SpellReply` to return correlated on the `CallId` the protocol already mints, so that a kernel answer is reachable from the browser.
7. As a maintainer, I want a test that drives a program spell end to end from the command line over a real socket and a README whose `:help` paragraph is true, so that the box advertises only what it does.

### Goal / non-goals

**Goal:** the six acceptance items on the epic — `help` and `help <path>`; a typed program spell reaching `SpellRegistry` with its result in the line; shell rows first and unchanged, nearest-match across both; the palette offering spells; an end-to-end test; a true README.

**Non-goals:** no new command mechanism beside the registry (ADR 0348); no redesign of the `:` prompt's or the palette's visual surface; not the agent bridge; not https://github.com/kamp-us/phoenix/issues/7713 (one token per parameter) — it stays standalone, and every criterion here is served by the dotted path form the parser accepts today (`help window.close`, `spell describe calc.eval`); not widening `RegistryFrame` (#7788, landed) — the spell catalogue is a different payload and gets its own frame.

### Resolved questions

Facts, settled from source at `origin/main` `d82d43b`:

- The shell rows are already in the registry (`shell/commands/spells.ts`), so "shell rows first" is a precedence rule inside one catalogue, not a second table.
- `SpellExecutor.execute(call, client)` is reusable by a socket handler as-is: its error channel is `never`, `SpellBridge` and `KernelBridge` already call it the same way, and `boot.ts` already builds it into the `Kernel` context; only `ServeDeskOptions.kernel`'s context type and `ServeOptions` need it added.
- `DispatchFrame.seq` / `pendingDispatch` in `client.ts` is the correlation shape; a `pendingCall: Map<CallId, Deferred<SpellReply>>` is its third hand-rolled copy and the frame carries the protocol's own `CallId`.
- `page/session-list.ts` needs zero edits to become the transport's first consumer.
- #7788's `REGISTRY_KIND` and ADR 0353's `KEYS_KIND` are both on `main`: adding a server frame written at socket open is established here.

Decisions put to the founder on grilling session https://github.com/kamp-us/phoenix/issues/8257: whether this epic supersedes #8161 (recommended: yes, child 1 is that work) and whether #7713 stays standalone (recommended: yes). The rulings are mirrored on this epic's comments.

### Approach

Phase 1 runs two children in parallel with no shared file: the transport (child 1) and the pure line resolution (child 2). Phase 2 runs the two surfaces in parallel: the command line (child 3, requires 1 and 2) and the palette (child 4, requires 1); child 1 threads the two props they consume (`call`, `spells`) through `AttachedDesk.tsx` → `Desk.tsx` once, so neither surface child edits `Desk.tsx`. Phase 3 is the proof and the README (child 5, requires 3 and 4). A builder on any child reads `.patterns/tuval-spells.md` and ADR 0348 first.

### Testing strategy

Child 1: `wire.unit.test.ts` round-trips and decode-refuses the three frames; `transport.integration.test.ts` sends `spell list` over a real socket and reads the catalogue frame at open and after reload; `page/session-list.unit.test.ts` keeps passing untouched. Child 2: `line.unit.test.ts` table-drives shell-row precedence (every existing case unchanged), the new `Call` arm, and nearest-match across both tables. Child 3 and 4: the existing jsdom component tests (`shell/ui/*.unit.test.tsx`, `palette/palette.unit.test.tsx`) extended with a scripted `call`; `page/boundary.unit.test.ts` keeps `node:crypto`-reaching modules off the page. Child 5: a `*-proof` test in the `agent-proof.unit.test.ts` / `shell/proof/end-to-end.integration.test.ts` style — real kernel, real socket, a program declaring a spell, the line's own `readCommandLine` output sent and the reply asserted. Validators are the repo's: `pnpm typecheck --force`, `pnpm lint:worktree`.

### Task-split rationale

Five children, three phases, split along the collision map rather than the story list: `wire.ts`, `client.ts`, `server.ts`, `host/serve.ts`, `AttachedDesk.tsx`, `Desk.tsx` are touched by child 1 only; `line.ts`, `errors.ts`, `line.unit.test.ts` by child 2 only; `CommandLine.tsx` by child 3 only; `PaletteHost.tsx` by child 4 only; the proof file and `README.md` by child 5 only.

- **Child 1 — the socket carries spells (story 6; prerequisite of 1, 2, 5).** Supersedes #8161. Three frames, `SpellExecutor` in `serve`, the socket session supplying the `Client`, `call` and `spells` threaded to `Desk` props. Phase 1.
- **Child 2 — the `:` line resolves through the spell index (stories 1, 3, 4; 2's parse half).** Pure and synchronous: shell rows via `resolveVerb` with `refusalMessage` wording unchanged, then the remaining input read against a `SpellIndex` built from the page-held `RegistryDescription` (`commands/parse/reading.ts`, already the palette's walk) into a `Call` arm carrying a `SpellCall`; `didYouMean` over `verbSpellings` ∪ rendered spell paths. Phase 1, parallel with child 1.
- **Child 3 — the command line sends the call and renders the reply (stories 1, 2).** `CommandLine.tsx`: send over `call`; a `HelpRows` result renders through `renderHelp`, any other result as its JSON, a `SpellReplyError` through `palette/call.ts` `failureLine`; the line stays open on a refusal and closes on a Msg as today. Phase 2, requires 1 and 2.
- **Child 4 — the palette reads the kernel's catalogue and awaits the kernel's reply (story 5).** `PaletteHost.tsx` drops its `descriptions`/synthesised `onCall`; `asSnapshot` takes `registry` from the `spells` prop; `onCall` goes over `call`. Nothing in `palette/` changes. Phase 2, requires 1, parallel with 3.
- **Child 5 — the proof and the README (story 7).** Phase 3, requires 3 and 4.

Not split further: a catalogue-frame child apart from the call/reply child would collide on every transport file. Not merged: 3 and 4 review differently and share no file.

### Vocabulary impact

No new glossary term. Three new wire kinds (`tuval/transport/spell-call/v1`, `tuval/transport/spell-reply/v1`, `tuval/transport/spells/v1`) named in `wire.ts`'s docblock beside `registry` and `keys`; the docblock's "a page learns state and never instructions" sentence stays true — a reply is an answer, not an instruction. `CommandLineResult` gains a `Call` arm in `.patterns/tuval-spells.md`'s "The parser" section. Containment on every child: `exempt` on the milestone's standing precedent (apps/tuval is a local app with no deploy and no flag substrate, ADR 0345).
