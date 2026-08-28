Welcome to the microhooks wiki!
# microhooks — Dev Notes

Scratch space for design decisions and debugging notes.

## Architecture

Small core + optional plugins. The core owns state; plugins are pure
functions over that state. Keep it that way.

## Decisions

- stdlib only where possible — fewer deps, fewer surprises
- config via file, not env vars (easier to diff/review)
- errors bubble up; no silent swallowing

## Debugging

If startup hangs: 9/10 times it's a stale lock file. Delete and retry.
Verbose mode (`-v`) prints each step with timestamps.

## Roadmap (rough)

1. stabilize current feature set
2. better error messages
3. maybe a proper plugin API
