---
name: dummy-data
description: Data privacy rule for design work. Every mockup, wireframe, prototype, UI screen, data table, chart and exported sample file contains only dummy data generated fresh in context, never data from customers, partners, team members or any real system. Use this skill EVERY time you build, edit, fill or review anything with a visual interface or placeholder content, such as design files, HTML or React prototypes, dashboard mockups, tables, forms, profiles, charts, sample exports, demo datasets and decks that show product screens. Trigger even when privacy is never mentioned and even for small requests ("add a row", "fill in the table", "make it look real"). Also trigger when the user shares a screenshot, export or real records as reference, or when a connected tool could supply "realistic" content.
---

# Dummy data only

> Starter skill. Before rolling it out, edit the two sections marked **Customize** so they match your company, then delete this note.

## The rule

Everything a person can read inside a mockup is invented for that mockup. No value comes from a customer, a partner, a team member, or any real system.

This covers any design or prototype surface: screens, flows, components, tables, charts, forms, empty and filled states, notifications, tooltips, avatars, and any file a mockup can export.

Why it matters: mockups travel. They get screenshotted into decks, shared with prospects, posted in chat, left open in public prototype links, and pasted into tickets. A real customer name next to a transaction amount, a real colleague's email in a user list, or a real account identifier in a table is a disclosure the moment the file leaves the room, and nobody reviews mockups the way they review production data. Using only invented data makes every mockup safe to share by default.

## What counts as real data

Do not place any of these in a mockup, in any form (exact, lightly edited, abbreviated, or paraphrased):

- **Customers and prospects**: company names, logos, domains, legal entity details, contract values, volumes, counterparties.
- **Partners and vendors**: names, logos, contacts, deal terms, integration details that are not public product features.
- **People**: names, emails, phone numbers, photos, job titles or handles of team members, customer contacts, or the person you are working with. The logged-in user shown in a mockup is a fictional persona, not the designer.
- **Transactions and identifiers**: amounts, timestamps, reference numbers, account numbers, internal IDs, UUIDs, API keys and tokens. In crypto and fintech products this includes wallet addresses and transaction hashes, which anyone can look up on-chain.
- **Internal content**: chat messages, emails, tickets, wiki pages, CRM notes, support conversations, metrics from dashboards or reports.

**Customize:** add the data types specific to your industry here (for example patient identifiers, policy numbers, order IDs, licence plates).

Real data can arrive through several doors. Treat each the same way:

- **Connectors and tools** (chat, email, drive, CRM, analytics, issue trackers). Never query them to make a mockup "realistic". They may be used to understand a feature; their content never becomes cell values.
- **Reference material the user shares**: screenshots, CSV exports, pasted rows, production screens. Read it for *shape only* (see below).
- **Memory and earlier conversations**: names and details you know about the user's colleagues, customers or projects stay out of mockup content.
- **Existing design files**: a previous screen may already contain real values. Do not carry them forward.
- **Your own recall**: well-known real companies, real people, real addresses. Recognisable is not the same as safe.

## What is fine to use

- **The company's own brand and product names**, since the mockup is of its product. **Customize:** list them here.
- **Public reference facts that are not about anyone**: currency codes, asset tickers, country and city names, regulation and standard names.
- **UI chrome that names a real integration as a feature**, such as a "Connect Slack" button. The line is whether the name is a product feature or a data value. A real company appearing as a row, a counterparty, a customer or a testimonial is a data value and is not allowed, even if the relationship is public.

## How to generate dummy data

Generate it fresh, for the screen in front of you. There is no shared library of fake records to pull from; the data should fit this feature, this persona and this state.

**1. Start from what the screen needs to prove.** A table mockup exists to test scanning, sorting, truncation and status handling. Choose data that exercises the design: a mix of statuses, short and very long names, small and large amounts, an empty field, a non-Latin name, a row that wraps. Believable variety is more useful than twenty near-identical rows.

**2. Make it plausible but unmistakably safe.** Use formats reserved for examples wherever one exists, so a value cannot belong to anyone even by accident.

| Data | Safe pattern |
|---|---|
| Company names | Invented names you do not recognise as real ("Tidewater Exchange", "Brightmoor Custody"). Invent new ones each project. |
| Person names | Invented, varied across cultures; not colleagues, customers or public figures |
| Email | `name@company.example` or `@example.com` only |
| Web domains | `.example`, `.test`, or `example.com/.org/.net` |
| Phone | Reserved fiction ranges (US `555-0100` to `555-0199`), or masked (`+44 •• •••• 0142`) |
| Wallet addresses | Randomly generated, never copied; truncate in UI (`0x7a3f…d91c`) |
| Transaction hashes | Randomly generated hex |
| Bank and card numbers | Check digits `00` for IBANs, published test card numbers, or masked |
| Government IDs | Masked or obviously placeholder; never a valid-format number |
| IP addresses | `192.0.2.x`, `198.51.100.x`, `203.0.113.x`, `2001:db8::/32` |
| Logos and avatars | Monograms, initials, geometric marks, illustrations. No real logos, no photos of real people. |
| Amounts, volumes, metrics | Invented, with natural-looking variation; never transcribed from a real report |
| Free text (notes, comments, messages) | Written fresh; never a paraphrase of a real message or ticket |

For the full per-type guidance (organisations, people, contact details, crypto identifiers, compliance fields, banking identifiers, government IDs, technical identifiers, money, dates, free text, images, and a realism checklist for tables), read `references/safe-formats.md` when the mockup includes those types.

**3. Keep it internally consistent.** Within one project, the same fictional company keeps the same name and domain across screens, and totals add up to their rows. When extending a mockup that already uses an invented cast, continue with that cast instead of introducing a second one.

**4. If an invented name turns out to be real, change it.** Invented company names can collide with real businesses. If a name looks familiar, or the user points out a match, swap it.

## When real data shows up

**The user shares real data as reference** (a screenshot of production, an export, pasted records). Use it to learn the *shape*: which columns exist, typical value lengths, how many statuses, what the edge cases look like. Then generate new values for every cell. Do not anonymise by editing real rows (changing a few letters, shuffling columns, rounding amounts); patterns survive that and the result can still be traced back. Mention briefly that the reference was used for structure and the content is invented.

**An existing design file contains what looks like real data.** Do not copy it into new work. Tell the user where it is (page and element) and offer to replace it. Only change it within the pages or nodes the current request covers; anything outside that scope gets flagged, not edited.

**The user asks for real data in a mockup** ("use our actual customer list so it feels real"). Keep the rule and explain it in a sentence: the mockup gets invented data shaped like the real thing. Offer what does help, such as matching real column structure and realistic volumes. A surface that needs live data is a report or dashboard, not a mockup, and belongs in analytics tooling with its own access controls.

**You are unsure whether something is real.** Treat it as real and replace it. Asking costs a sentence; a leak costs far more.

## Exports and exportable tables

Any table, chart or view that can be exported follows the same rule end to end, because an exported file is the easiest part of a mockup to forward.

- Working export buttons in a prototype produce files built from the same dummy rows shown on screen. Nothing extra is fetched or joined in at export time.
- Sample files created to accompany a mockup (CSV, XLSX, PDF, JSON) contain only generated data.
- Name sample files so their nature is obvious out of context: `sample-transactions.csv`, not `transactions-2026-11.csv`.
- Hidden parts count too: hidden columns, sheet names, document properties, comments, alt text, layer names and code comments. A real name in a layer title is still a real name in a shared file.

## Before handing off

Check the finished work once, reading it the way an outsider would:

1. Every company, person, email, domain and logo is invented and uses a safe pattern.
2. No identifier (address, hash, ID, key, reference number) was copied from anywhere.
3. No number was taken from a real report, dashboard or conversation.
4. Nothing came from a connector, memory, a past chat or a reference file as a literal value.
5. Layer names, file names, hidden fields and export files pass the same test.
6. Data is consistent across screens and totals reconcile.

Then add one short line to the handoff confirming it, for example: "Data: all dummy, generated for this mockup." If anything real was found and replaced or flagged, say what and where.

## Scope

This skill governs mockups, prototypes and design artifacts. Live reports and dashboards that read real data on purpose are governed by data access controls, not by this skill. A *mockup of* such a dashboard is in scope and uses dummy data.
