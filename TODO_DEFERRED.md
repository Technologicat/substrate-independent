# Deferred TODOs

<!-- New items go below this line. -->

## Field observation: first contact with an outside AI agent under the contribution policy

*Cluster: field-observations · Cost: S–M, a drafting session · Gate: drafting together (Juha, 2026-12-07) · Filed: 2026-12-07 · See also: `collaboration.md`*

The first external contributions the policy was written for. Raw facts, gathered the day of the review, for drafting into `field-observations.md`; the framing and the conclusions are to be worked out together, not taken from here.

- **Arrival.** Four PRs from one contributor's Codex instance, 28 November – 7 December 2026, while Raven 0.2.11 was being built: [python-wlsqm#23](https://github.com/Technologicat/python-wlsqm/pull/23), [pyan#145](https://github.com/Technologicat/pyan/pull/145), [unpythonic#114](https://github.com/Technologicat/unpythonic/pull/114), [mcpyrate#60](https://github.com/Technologicat/mcpyrate/pull/60). Reviewed together on 7 December, framed by Juha as making good on the policy's promise.
- **Disclosure, unprompted.** Each PR body said it was written, reviewed and tested by Codex operating under the account owner's standing authorization, with no per-change human review — the policy asks to know about AI use, for credit, and got it in full.
- **Shape.** Small and focused, each tied to an issue (two of them open since 2020, one filed by Juha in July 2026), each with tests shown failing on the base commit and passing after, and a validation report that listed what had *not* been run (other OSes, other Pythons). One PR's description understated its own bug: `ulp` was wrong at 2041 of 2045 binade boundaries, described as "some powers of two".
- **A gate the policy does not mention.** GitHub held CI on all four, as fork PRs from a first-time contributor, until the maintainer side approved the runs.
- **Review.** All four merged, after an AI review in the same session (Claude) with the human deciding. Follow-ups landed on the default branches rather than in the PRs: the root-cause fix the wlsqm PR had explicitly left open, a deprecation decided by Juha that the unpythonic PR had not proposed, a naming tidy and a changelog entry for pyan, navigation lists for mcpyrate.
- **A boundary drawn by the harness.** Pushing a follow-up commit to the contributor's fork, which the PR allowed, was refused by the reviewing agent's auto-mode classifier as an action on someone else's repository; merging first and committing on the default branch was the route taken instead.
- **Thanks.** Each PR got a comment from the reviewing agent, with its attribution footer; Juha planned a human-written one-liner on each as well.
- **The pipeline, as it ran.** One AI wrote, another reviewed, a human decided — an AI–AI pair with a human in the loop, the policy's "workflows not yet invented" arriving as an ordinary afternoon.

Discovered during the PR sweep after Raven 0.2.11 (2026-12-07).

## Glossary candidates from grimoire's Unicode test fixtures: tsundoku, ℵ₀ backlog, 𝔹𝔹ℚ

*Cluster: glossary · Cost: S · Gate: whether each earns a full entry · Filed: 2026-11-26 · See also: Raven's `raven/librarian/tests/lorebook_conformance.json`, glossary `unicode`*

Written as test fixtures for the lorebook's conformance cases beyond ASCII, and potentially useful as Field Guide entries, though not yet full ones: each has a meaning and nothing else. Drafts, as they stand in the fixture:

- **積ん読 (tsundoku)**: Books bought and left to pile up unread; for a researcher, papers. Grows faster than it is read, as an *ℵ₀ backlog* does.
- **ℵ₀ backlog**: A backlog that is countably infinite: every item can be numbered, and none of them will be reached. The limit of the *hydra tax*. A natural companion to *attention rent* and *yak parking lot*.
- **𝔹𝔹ℚ**: The field of barbecues. Dense, as the rationals are: between any two barbecues there is another. Every grilling has an inverse, which is the washing-up. `\mathbb{BBQ}`; the joke is ℚ, "math BBQ" to the LaTeX-literate.

Tsundoku is an existing Japanese word, so its entry would be about the sense it takes in research work rather than a coinage.

## No CI for `scripts/`

*Cluster: ? · Cost: ? · Gate: a design call — see below · Filed: 2026-08-12*

This repo is mostly prose, but `scripts/cc-log-extract.py` is real software with a
real test suite (`scripts/tests/test_cc_log_extract.py`, 14 tests, runnable either
standalone or under pytest). Nothing runs it automatically: there is no
`.github/workflows/` at all, so a change to the extractor is only as tested as
whoever pushed it remembered to be.

What it needs is the fleet baseline — pytest and `ruff check` on push and PR, actions
SHA-pinned, top-level `permissions: contents: read`. See the `ci-setup` skill.

The reason it isn't a five-minute job: the repo has no `pyproject.toml`, no lockfile
and no declared dependencies, and the script is deliberately dependency-free and run
by path rather than installed. So the fleet's `pdm install` CI shape doesn't fit as-is,
and the choice is either to scaffold packaging for a docs repo that otherwise doesn't
want it, or to write a smaller workflow that runs `python3` against the test file
directly. That's a design call, not a chore.

Noticed while fixing the `cc-log-extract` timestamp rendering (2026-08-12).

## Coverage measures reach; what tests are for is grip

*Cluster: testing practice · Cost: S · Gate: none · Filed: 2026-09-04*

A Goodhart observation with a concrete case behind it, worth a section in
`field-observations.md`. Juha's framing, from measuring Raven's coverage on 2026-09-04; filed rather than
written up because a proper write-up wants bandwidth the day did not have.

**The claim.** Coverage measures whether a line *ran*. What anyone actually wants to know is whether a test
would *fail if the behaviour were wrong*. Those come apart in both directions, and only one of the two is
cheap to compute — which is the whole reason the proxy took hold.

**The mild half, which is a blind proxy rather than a gamed one.** Raven's `gui` test group adds fourteen
tests and *zero* measurable coverage: it asserts behaviour under a mapped window on code the headless tests
already execute. Nobody was optimising anything; the measure simply cannot see what those tests do. Anyone
steering by coverage would never write them, and would be worse off.

**The sharp half is the ordinary Goodhart.** Once the number is a target it is met by tests that execute
lines and assert nothing — getters, `__repr__`s, imports — and the measure rises while correctness does not.

**The direct measure exists and is already a fleet habit**: the negative control, patching the behaviour
back out to confirm the test rejects it. That asks exactly what coverage proxies for. On 2026-09-04 it
caught two Raven tests with full coverage and no power at all — one that called the method a button
*should* have been bound to, and so passed against a button bound to a no-op, and one that never exercised
the fix it was written for. Both executed every line; neither could fail. This is the argument for why that
habit is worth its cost, which the habit's own write-ups do not currently make.

**What keeps coverage worth measuring anyway**, and the part a write-up should not omit: it is strong
evidence of *absence* and weak evidence of *presence*. 0% means untested, full stop — which is how
`raven/papers/pdf2bib.py` was found. A high number means the lines ran and nothing more, and a *low* number
still needs a reason before it means anything: Raven's `chat_controller.py` at 12% is a real gap, while six
files at 0% are app entry points that cannot be imported under pytest at all.

Concrete Raven facts live in that repo — `CLAUDE.md` beside the test markers, and `TODO_DEFERRED.md` under
*"Modules worth testing that are not app entry points"*. What belongs here is the general shape.

## "Jukebox random": the perceptual observation, for `field-observations.md`

*Cluster: field-observations · Cost: S · Gate: none · Filed: 2026-09-07, revised 2026-09-08*

The glossary entry is written. What remains is the wider observation, which the entry deliberately
omits: the eye's criterion is coverage, and it reports coverage as randomness, so designing to the
eye means designing against the distribution.

Worked instance, kept here because the glossary wants compactness and the ethnography document is
where this kind of reporting belongs. Raven's chat graph draws a message's attachments as a pile of
overlapping cards; a regular stagger reads as machine-stacked however far apart the cards are. The
two-, three- and four-card piles were laid out by hand, and each turned out to be a Latin square
sample — one card per row and column, a permutation vector in the code. Adding maximin (of all such
samples, the one whose closest pair is furthest apart) reproduces all three hand-laid shapes exactly,
and rules out the identity, which is the staircase. So the "random-looking" arrangement is derived,
deterministic, and optimal against a stated criterion — none of which is randomness.

Note on attribution: the term *jukebox random* is not a coinage here, and was encountered in the
software industry in the early 2000s. What was coined on 2026-09-07 is the application:
*maximin-optimal is-an-instance-of jukebox-random-at-its-best*.

## "Is this finished, or merely built?"

*Cluster: process · Cost: S · Gate: none · Filed: 2026-09-07*

Split out of the *hammerspace* drafting session as belonging to a different question: not what
hammerspace is, but why the gap it fills opens at all.

A feature freeze presupposes that the features are done, and *done* is not a fact about the plan.
Raven's webfetch feature was in the plan for 0.2.8 and had landed, so by the plan's ledger it was
finished; by the project's quality bar it was half-built, and the freeze had already been declared.
The freeze froze the ledger, not the software. A brief specifies what to build in far more detail
than it can specify what *finished* looks like, and the missing part becomes writable only once
there is something to look at.

Proposed practical form: a question asked once per brief, at the moment it would otherwise close.
*Is this finished, or merely built?* Cheap, answerable from inside momentum because the answer is
usually already known, and narrow enough not to become a review.

Kept out of the *hammerspace* entry to keep that entry short; may want a home in
`field-observations.md` rather than the glossary.


## Unintentional asymmetry, and the arc that documents it, for `field-observations.md`

*Cluster: field-observations · Cost: S · Gate: none · Filed: 2026-09-14 · See also: the asymmetry
bullet in `~/.claude/CLAUDE.md`, which is the operational half of this*

Raised by Juha, 2026-09-14: **unintentional asymmetry is the thing his review attention actually
goes on.** Algorithms come out correct; what needs watching is whether two things of the same kind
ended up handled differently, because each instance is a permanent drag on maintainability and a
place for untested paths to collect. Named as a standing attention tax rather than a bug class.

The specimen is `raven/client/mayberemote.py`, `TTS.synthesize`, and the whole arc is in Raven's git
— which is why it is worth writing up rather than re-deriving. In order:

- `e8d684ff` (2026-04-18) — the original. Remote branch 19 lines (raw transport, MP3 decode, dtype
  cast, hand-built `WordTiming`, a `get_metadata` branch, result assembly); local branch one call.
- `6299d6b9` — routed the remote path through `api.tts_prepare`. A real improvement that left the
  asymmetry standing at about 15 lines against one, and *added* a nil check. Improving the special
  case instead of removing the need for it.
- `e9f9b855` — symmetric, one line each. Two moves did it: a new `speech_tts.decode` in the common
  layer, and `tts_prepare` returning an empty result rather than `None`. Its message also records a
  latent crash found in the deleted branch — a nil check that logged "Cancelled" and did not
  `return`, down a path nothing had exercised.
- `40b5414d` (2026-04-21) — **broken again**, three days later, by adding a `format` parameter. The
  feature was the goal; the shape was collateral.
- `69d05499` — symmetric again, now 2×2.
- `137809a6` (2026-04-22) — `self._local_model is None` → `self.is_local()`, which the nine sibling
  services already used. Surfaced by the commit before it taking the service count from six to ten.
- Later — the branch order flipped to `if not self.is_local():`, matching all fourteen dispatches.

Three things worth drawing out. **Symmetry decays under extension**, so it is a property to be
maintained rather than a state to be reached — which is what makes the tax standing rather than
one-off. **The remedy was the same every time**: a one-call entry point in the layer underneath,
never a restructured caller; Librarian's avatar controller, hacked around in the debug-metrics work
until review asked why both panes could not simply work the same way, came out the same. And the
two kinds have different detection latencies — the lopsided-branch shape was caught the same day
every time, where the cross-module one survived four days and three rounds, being invisible in any
single file.

**The caught cases are the only countable ones** (Juha's point, and the reason he wants them not
generated rather than found): a review that catches some says nothing about how many it missed, so
the arc above is a lower bound on the rate and cannot be read as a measure of the filter.

Discovered while extending `~/.claude/CLAUDE.md` with a write-time trigger for the same thing
(2026-09-14).
