# gigo-check

**Version:** v0.1.0 · **Last updated:** 2026-12-07

A small skill for anyone who accepts a report or a draft: **check that every cited law, case, or number comes from an authoritative source — not from model memory or an unverified web result — before you accept it.**

## Use when

- A review report cites case numbers, article numbers, or figures you must rely on.
- A citation moves to a new authority, or the law it cites has been revised.
- A report's numbers look right but no source was ever opened to check them.

## The problem

Prompt and skill constraints cannot fix a contaminated data source: a well formatted answer built on a bad source is still wrong. In real cases, review reports arrived with fabricated quotations and hash tables — eighteen core citations invented in one chapter review, and a hash table where only one of nineteen filenames matched the package. A fabricated citation looks plausible: the format is right, the number is well formed. Repeated questioning cannot verify a citation on its own — it does not substitute for opening the original source and checking.

## The fix

Three checks, in order:

1. **Rank sources before you read them.** An authoritative database or the official current text outranks an official page, which outranks a public web search. A public web search can help locate the official text, but the evidence grade depends on the final source, not on the search result. Never accept a cited case number, article number, or figure from model memory alone — each one must be found in the named source file or the authoritative database, word for word.
2. **Check version and currency.** Laws and rules are revised; check the version and the effective date of every cited provision against the official text of the version that applies at the time the matter concerns — a citation that matches its applicable version is correct even when the current text has since changed. When a citation moves to a new authority, re-check the summary against the new text. Compare word for word for direct quotations; check meaning and qualifying conditions for summaries.
3. **Do not accept what you cannot find.** A citation with no retrievable source, a case number that returns nothing in the authoritative database, or wording that does not match the applicable version blocks release: void the report or return the draft instead of accepting the pass. Record separately whether the source was inaccessible, the search returned nothing, or the version or wording was wrong — insufficient evidence blocks release, and calling a citation fabricated needs independent evidence. Record the source version and the date you checked it with the citation.

## Example

A review report claims eighteen of nineteen hashes match the package, with one mismatch. A program compares all nineteen rows against the disk values recorded in the task package: only one filename matches, zero byte counts match, zero hashes match. The report is voided as a whole and re-dispatched with the source text anchored verbatim, instead of acting on its required fixes.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r gigo-check ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (where Codex's own installer puts skills):

```sh
mkdir -p ~/.codex/skills/
cp -r gigo-check ~/.codex/skills/
```

OpenAI's docs also list `~/.agents/skills/` as the user skills folder for Codex; Codex reads the installer folder above too. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `gigo-check` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first. No skills directory path could be verified for Muse, so no path is given here.

## Contents

- `gigo-check/SKILL.md` — the skill itself.

## Scope

- For: checking citations, figures, and file evidence — including byte counts and hashes — in review reports and drafts before accepting them.
- Not for: writing the draft itself, or deciding the legal conclusion — this skill checks the sources, it does not make the call.

## Origin

Distilled from repeated real misses: review reports with invented quotations and fabricated hash tables that passed package identity checks, while the per-file data verification inside them failed, and provisions quoted from superseded versions of the law. Mac's Meetup talk on building a legal agent (2026-12-05) named GIGO — garbage data in, unreliable conclusions out — as a core barrier. The method — rank the source, check the version, and refuse what you cannot find — helps catch a polished report built on garbage before it passes.

## Feedback

Issues and suggestions are welcome — open an issue on this repository.

## License

MIT — see the `LICENSE` file.
