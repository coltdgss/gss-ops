# gss-ops: rules for AI sessions

- Home of G-001, the internal operations and finance web app for every G-SS Labs app (display name T-HUB). Build has not started; the repo only holds this file and `README.md`.
- The design source is the internal G-001 specification. Build from it, and when building shows the spec is wrong, raise a change request instead of letting the code diverge.
- Apps report to G-001 through the GSS Integration Contract in `coltdgss/gss-core` (`gic/`). Do not copy or fork the contract here.
- No secrets, keys or account identifiers in this repo.
- Settings that move money or switch ads on (ad serving, ad spend, prices) are the Owner's decision. AI never turns them on or raises them.
- AI never merges, publishes, deletes, changes accounts or spends money. Open a draft PR. The Owner approves those actions.

## Coding discipline

Source: gss-joryu-brain, references/17 §3. These rules apply to every AI session in this repo.

- Every changed line traces back to the task, issue or acceptance criterion you are working on. Nothing else goes in the diff.
- Do not reformat, rename, refactor or reword comments outside that scope, even where you would write it differently. Match the style already in the file.
- If you find unrelated dead code or a bug, write it in the PR description. Do not fix or delete it in the same PR.
- Clean up only what your own change left unused: imports, variables, functions.
- Add no feature, setting, parameter or abstraction that the task does not ask for. Prefer the shortest code a reviewer can read in one pass.
- Write your assumptions in the PR description and go on with the most likely reading. If the spec is wrong or missing, raise it as a change request or a question. Never let the code silently drift from the spec.
- Done means verified: name the test or check that proves the change, and run it before you report the task as done.
