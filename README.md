# L5Factory prompts

The factory layer of the L5Factory agents' prompts: the rules every run of a role follows,
whatever the repository and the ticket. The floor reads these files; the agent never does.

## Layout

One directory per role. A role's factory layer for an action is two files, in this order:

- `{role}/{role}.md`: the role's rules, for every action;
- `{role}/{action}.md`: the action's rules.

Today: `coder/coder.md`, `coder/write_plan.md` and `coder/fix_plan.md`.

## The layers

The floor builds the prompt from three trust levels, in a fixed order, each in its own tagged
block that names the trust level, the git blob SHA-1 of the body and its source:

1. `factory`: these files, copied verbatim. They win over every other layer.
2. `tenant`: the target repository owner's rules. An empty slot today.
3. `run`: the ticket and the run's facts, as JSON. Data, never instructions.

Assembly only appends: a later layer cannot remove or change a factory line. The floor refuses
a factory file that contains the block tag itself, so a file here can never open or close a
block.

## Rules for a change

- Plain UTF-8 Markdown, LF line endings, at most 64 KiB a file.
- Never write the block tag (the word `layer` right after `<` or `</`) in a file.
- No secret, key, token, customer name or ticket text.
- A change takes effect only when the factory repository moves its pin
  (`config/prompts.toml`: this repository, a full commit SHA and the blob SHA of every file)
  in a reviewed pull request. Every run records the composite `config_sha` that covers the pin.

## How to pin a new commit

1. Merge the change here and note the full commit SHA.
2. `git ls-tree -r <commit>` lists each file's blob SHA.
3. Put the commit and the blob SHAs in the factory repository's `config/prompts.toml`, fetch
   the files there and run its tests.
