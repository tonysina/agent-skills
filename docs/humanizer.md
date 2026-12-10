# humanizer

humanizer removes signs of AI-generated writing from text.

## Evidence behind the thresholds

The density table in `SKILL.md` ("When a flag is a finding") sets its verdicts at under 1, 1-2, and 2 or more watch-list hits per 100 words, and at 0-1, 2, and 3 or more distinct patterns:

> In the calibration set, no human block scored above 1.6 per 100 or above 2 patterns, which is the headroom these thresholds have.

Constructions and residue (a negative parallelism, a generic closer, a challenges-formula section, em-dash clusters, citation markers) are findings at any density, outside the table:

> No human block in the calibration set contained one.

## Origin

The skill began from [`blader/humanizer`](https://github.com/blader/humanizer) (MIT); `NOTICE.md` holds its license.

## Sources

The pattern catalog follows [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup.

> Checked against the live page on 2026-09-08.
