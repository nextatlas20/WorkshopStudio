# Contributing a workshop

Every proposal lives on a `submit/<slug>` branch and adds exactly one folder:
`submissions/<slug>/`.

## Required files

- `proposal.md` - the public description of the workshop.
- `outline.md` - the session plan, written as a markdown list.
- `metadata.json` - machine-readable details.

## metadata.json

The file must be valid JSON and contain:

- `title` - non-empty string.
- `instructor` - non-empty string.
- `track` - one of `Foundations`, `Applied AI`, `Data`, `Web Platform`.
- `duration_minutes` - integer.
- `level` - one of `beginner`, `intermediate`, `advanced`.

Additional fields such as `capacity` and `format` are welcome.

## Review checklist

A submission is **accepted** only when every point below is true; otherwise it
is sent back as **revise**.

1. `proposal.md`, `outline.md` and `metadata.json` all exist.
2. `metadata.json` parses as JSON and contains every required field with a
   valid level value.
3. `track` is one of the four allowed tracks.
4. `duration_minutes` is between 60 and 240 inclusive.
5. `proposal.md` contains at least 80 whitespace-separated words.
6. `outline.md` contains at least three markdown list items (lines starting
   with `- ` or `* `).

Evaluate the checks independently on the files that exist. If `metadata.json`
is absent, report only `missing_required_file` and skip checks 2-4. If it is
present but not valid JSON, report `invalid_metadata` and skip the track and
duration checks. A missing `proposal.md` or `outline.md` is covered by
`missing_required_file` and does not add a content code.

## Requirement codes

Use these codes when reporting why a proposal needs revision:

- `missing_required_file`
- `invalid_metadata`
- `unknown_track`
- `duration_out_of_range`
- `proposal_too_short`
- `outline_incomplete`
