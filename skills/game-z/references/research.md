# Research with GAME-Z

## Player fit

“Can I play this offline in short sessions?” Check platform and game identity first. Look up the relevant trait in the user's language. For example, a Japanese request for solo play could use this `catalog` input.

```json
{"query":"一人で遊べる","locale":"ja-JP","free_only":true}
```

With free filtering, `paid_only` means matching values cost points. A `no_match` result means no visible definition matched the phrase. Neither tells you a game lacks the trait.

Low social pressure may support a solo recommendation. Offline support and session length each need separate evidence. Check `profile` for an appropriate store listing and distinguish the game from a demo. Language support for menus, subtitles and voice can differ. Confirm the requested feature before claiming a match.

## Competitors and publishing

“Which PC rivals should we study before greenlighting our game?”

1. Align genre, audience, region, platform and dates with the user's decision. A slice is a selected collection of games. Discover allowed slice codes and conditions with `catalog` type `filters` only if needed. Studio country, publishing territory and supported languages answer different questions.
2. Use `search` with `filters` for a small candidate sample. Use only filterable metrics for numeric conditions. Put a title constraint inside `filters.keyword` when filtering. A truncated sample cannot establish a market ranking.
3. Screen candidates in one batch of values where possible. Use `compare` with a subject and references for a head-to-head matrix or `shortlist` for a selection from known candidates. Skip these if the data already answers the question.
4. Benchmark against `landscape` with an explicit `metric` and matching filters. State the segment, time window, valid count and uncertainty. Product quality alone cannot establish sales, market share or audience demand.

## Timing and changes

“Which launch weeks are crowded?” Resolve relative dates against today. Keep the requested window, use `calendar` with ISO dates and inspect `daily_game_counts` across the full interval. A game can appear on multiple days. Named samples can be truncated. Empty days may contain releases with only month-level precision.

Use `fact_check` for conflicting records and `brief` for a focused release or platform summary. Check source, date precision and status. High date confidence cannot confirm an announcement or prove a launch happened. For updates on the user's followed games use `changes` and resume from the last successful cursor.

## Interpret the numbers

- Check each definition's unit, direction, range and `does_not_establish`. Use `catalog` with exact `keys` and `detail: "full"` for clarification. Omit `query` when providing keys.
- For gameplay traits (MegaFeature), strength describes how prominent the trait is. A stronger feature may suit one audience and deter another. Read composite and derived metrics according to their stated purpose. Avoid counting both a composite and its components as independent evidence.
- Preserve physical units, explicit booleans and valid zeros. Score confidence concerns the estimate. Coverage concerns the sample. Neither measures quality.
- For joint coverage use `catalog` type `coverage` with the same `filters` and up to four aggregatable keys. Use `joint_numeric_valid` for overlap and `numeric_valid / games` for individual coverage when available. A null count is unavailable. Avoid inferring overlap from individual totals.
