---
name: gigo-check
description: Check that every cited law, case, or number comes from an authoritative source and not from model memory or an unverified web result, before you accept a report or a draft.
---

# GIGO check for cited sources

## Treat the source as the verdict

- Garbage in, garbage out: prompt and skill constraints cannot fix a contaminated data source. A well formatted answer built on a bad source is still wrong.

- Rank sources before you read them. An authoritative database or the official current text outranks an official page, which outranks a public web search. Public web search is low signal-to-noise: it cannot reliably separate an authoritative announcement from a repackaged marketing post. A public web search can still help locate the official text, but the evidence grade depends on the final source, not on the search result.

- Never accept a cited case number, article number, or figure from the model memory alone. Each one must be found in the named source file or the authoritative database, word for word.

## Check version and currency

- Laws and rules are revised. Check the version and the effective date of every cited provision against the official text of the version that applies at the time the matter concerns. A provision that was once accurate is not proof that it applies to the matter at hand.

- When a citation moves to a new authority, re-check the summary against the new text. Changing only the number while keeping the old summary is a known failure mode.

- Compare word for word for direct quotations; check meaning and qualifying conditions for summaries.

- Record the source version and the date you checked it with the citation, so the next reader can tell whether the check is still fresh.

## Check for hallucinated citations

- A fabricated citation looks plausible: the format is right, the number is well formed. Repeated questioning cannot verify a citation on its own — it does not substitute for opening the original source and checking.

- Watch for the warning signs: a citation with no retrievable source, a case number that returns nothing in the authoritative database, or a provision whose wording does not match the applicable version.

- When a citation cannot be found in the named source or the authoritative database, do not accept the pass and do not act on the required fixes: void the report or return the draft. Record separately whether the source was inaccessible, the search returned nothing, or the version or wording was wrong — insufficient evidence blocks release, and calling a citation fabricated needs independent evidence. A dedicated citation checker and a rewrite-facts check are optional aids, not requirements.

- When the source is found but the cited version or wording is confirmed wrong, block acceptance the same way: void the report or return the draft.

## Check file evidence

- When a report cites file evidence, confirm each filename against the actual inputs, recompute byte counts and full hashes from disk, and do not trust a table copied from the report. If a file is missing or a value does not match, stop and void the report or return the draft.

## Available connectors

- Use your agent's connector and skill search to find related tools before building a new one.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up, or build a custom connector.

## Alternatives for better results

- Ask the drafter or reviewer to list each citation with its source location before you start, so a missing source is visible at once.

- When the authoritative database is out of reach, mark the citation as unverified instead of accepting it on the strength of a web search result.
