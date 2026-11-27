# Third-party design skills in this folder

Three public skill sets are vendored here as written guidance, pinned to
the commit they were copied from. Only Markdown was taken: no scripts,
hooks, binaries or assets from any of them run in this repository.

| Folder(s) | Source | Licence | Commit |
|---|---|---|---|
| `emil-design-eng`, `animate`, `animate-expo`, `review-animations`, `animation-performance`, `choreograph`, `gestures`, `mobile-native`, `break-ui`, `remove-animations`, `find-animation-opportunities`, `pick-ui-library`, `apple-design` | https://github.com/emilkowalski/skills | MIT (`emil-design-eng/LICENSE`) | `64eb3deb9a5fbfa041faf783e0bc3fd635872e9c` |
| `impeccable` | https://github.com/pbakaus/impeccable | Apache-2.0 (`impeccable/LICENSE`, `impeccable/NOTICE.md`) | `2fc5e1459efbbf06d92c7306517c286bf12490cf` |
| `design-taste` | https://github.com/Leonxlnx/taste-skill | MIT (`design-taste/LICENSE`) | `952435f63acece7d2fcb4b4d3c1786c1c43603e0` |

## What was changed

- **All three:** long dashes replaced with hyphens; a note added that
  this repository's kit and the business's design system come first.
- **emilkowalski/skills:** the "Initial Response" greeting block was
  removed from each skill (builds here run without a person to greet),
  and `disable-model-invocation` was removed so a build can load them.
  Skills not copied: `improve-animations`, `prototype`, `learn-taste`,
  `ask-emil`, `ask-sonner`, `write-swift`, `animation-vocabulary`. Where
  a copied skill names one of those, skip that step.
- **impeccable:** `SKILL.md` was rewritten for this repository. The
  references copied are the self-contained ones; the playbooks built
  around the original's command line tool (`new-work`, `critique`,
  `live`, `generate`, `component-review`, `hooks`, `doctor`, `init`,
  `document`, `extract`, `foundations`) were left out. In the copied
  references, steps that ran that tool now point at the `screenshot-ui`,
  `review-product-design`, `review-animations` and `verify-build` skills,
  and the live-mode sections and report upload step were removed.
- **taste-skill:** `SKILL.md` was rewritten for this repository (its
  starter kit, dealers, checker and gate were left out). Only the five
  copy references were copied. In `copy.md` the sections that allowed
  assumed prices, hours, contacts and coined names for demo sites were
  replaced with "Facts come from this business".

## Updating

Copy the newer Markdown from the source at a new commit, reapply the
changes above, and update the commit in the table. Read what you copy
before you commit it.
