# Dummy data skill for Claude

A Claude skill that keeps real customer data out of mockups. Whenever Claude creates or edits a UI, table, chart or export, it fills it with fresh, invented dummy data instead of names, amounts, wallet addresses or transaction hashes from real systems.

## Why

Mockups travel. They get screenshotted into decks, posted in chat threads, attached to tickets and left open in public prototype links, and nobody reviews them the way they review production data.

In fintech the risk is sharper: a wallet address or transaction hash looks like placeholder text, but anyone can look it up on-chain.

Lorem ipsum is not the fix either, because it hides the layout problems a design should expose. This skill asks for data that is realistic in shape and invented in content.

## What the skill does

- Generates every visible value fresh for the screen being built.
- Treats real screenshots, exports and pasted records as a reference for structure only, never as cell values.
- Refuses to pull "realistic" content from connected tools such as chat, email, CRM or analytics.
- Uses formats that cannot belong to anyone, such as `.example` domains, reserved phone ranges and randomly generated identifiers.
- Applies the same rule to exported files, layer names and hidden fields.
- Ends each handoff with a short check and a line confirming the data is all dummy.

## What's in this repository

| Path | What it is |
|---|---|
| `dummy-data/SKILL.md` | The skill: the rule, what counts as real data, how to generate dummy data, and the handoff check |
| `dummy-data/references/safe-formats.md` | Per-type guidance: organisations, people, contact details, crypto identifiers, compliance fields, banking and government IDs, technical identifiers, money, dates, free text and images |
| `dummy-data-skill.zip` | The same folder zipped, ready to upload |

## Install

**In Claude (web, desktop or mobile app)**

1. Download `dummy-data-skill.zip` from this repository.
2. In Claude, open **Customize > Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**, and select the ZIP.
4. The skill appears in your skills list, where you can switch it on or off.

Menus can change, so check Anthropic's guide if yours look different: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude). On Team and Enterprise plans an owner can also provision the skill for the whole organization.

**In Claude Code**

Copy the `dummy-data` folder into `.claude/skills/` in your project, so the file sits at `.claude/skills/dummy-data/SKILL.md`.

## Customize it before you roll it out

This is a starter. `SKILL.md` has two places marked **Customize**:

1. **Your industry's data types.** Add the identifiers that are sensitive in your product, for example patient identifiers, policy numbers or order IDs.
2. **Your own brand and product names.** List the names that are fine to show because the mockup is of your product.

Also review section 5 of `references/safe-formats.md` (compliance fields for fintech and crypto) and delete it if it does not apply to you. When you have finished, remove the "Starter skill" note at the top of `SKILL.md` and re-zip the `dummy-data` folder.

## Try it

After installing, ask Claude for something like "mock up a transactions table for a payments dashboard". Every company, person, amount and identifier in the result should be invented, and the reply should end with a line such as "Data: all dummy, generated for this mockup."

## Scope

The skill covers mockups, prototypes and design artifacts. Live reports and dashboards that read real data on purpose are a matter for data access controls, not this skill.
