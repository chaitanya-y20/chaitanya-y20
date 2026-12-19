# Chaitanya Reddy

Software engineer building RAG and AI systems. I care about retrieval quality,
backend reliability, and the parts that decide whether a system holds up in
production rather than in a demo.

Hyderabad · Python, TypeScript, SQL · [LinkedIn](https://www.linkedin.com/in/yerrasani-chaitanya-reddy-742b0915a)

## Selected upstream contributions

Merged pull requests in projects I do not own.

| Project | Change | Stars | Merged |
|:--|:--|--:|:--:|
| [open-notebook](https://github.com/lfnovo/open-notebook/pull/1750) | Ask before discarding unsaved edits when navigating away | 43k | Dec 2026 |
| [TinyGo](https://github.com/tinygo-org/tinygo/pull/6634) | Mark stm32u585 as inheritable-only in the target list | 18k | Nov 2026 |
| [Corsair](https://github.com/corsairdev/corsair/pull/1845) | Delete the local webhook row by its entity, not its id | 15k | Dec 2026 |
| [Soup](https://github.com/MakazhanAlpamys/Soup/pull/1496) | Detect data format from a bounded prefix | 11k | Oct 2026 |
| [Repowise](https://github.com/repowise-dev/repowise/pull/2895) | Name an Extract Method helper in the file's language | 8.6k | Oct 2026 |
| [Woodpecker CI](https://github.com/woodpecker-ci/woodpecker/pull/7391) | Add CI_FORGE_HOST as a built-in pipeline variable | 8.4k | Nov 2026 |
| [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing/pull/612) | Mask prose that follows a fenced list item | 6.8k | Dec 2026 |
| [Apache Iggy](https://github.com/apache/iggy/pull/4716) | Multi-tenant Go producer and consumer example | 5.5k | Nov 2026 |
| [Neo.mjs](https://github.com/neomjs/neo/pulls?q=is%3Apr+author%3Achaitanya-y20+is%3Amerged) | Four fixes: worker context roots, dialog hover, dock ordering | 3.4k | Nov 2026 |

## Things I build and run

**[Cricshelf](https://www.cricshelf.com)** searches every clip published by the BCCI,
the IPL and the WPL, by player, match, year or category. The index is built for
browser-side search, so the whole catalogue ships with the page and nothing needs a
server to answer a query.

**[Where is Cricket](https://whereiscricket.com)** answers which television channel and
which streaming service carries a given match, for viewers in India, the USA, the UK,
Australia, Canada, Germany and France. Every card carries the source it was checked
against and the date it was last checked, because a stale rights answer is worse than
no answer.

## How I work

- **Reproduce before fixing.** A bug I cannot trigger is a bug I cannot claim to
  have fixed.
- **Prove the fix bites.** The test fails on the parent commit and passes with the
  change, or the fix is not finished.
- **Chase the class, not the instance.** If one handler truncates a value at the
  wrong length, its siblings usually do too.
