# Safe formats for dummy data

Per-type guidance for generating values that look right in a design and cannot belong to anyone. Examples here show the *pattern*; generate new values for each project instead of reusing these.

## Contents

1. Organisations
2. People
3. Contact details
4. Crypto identifiers
5. Compliance fields (fintech and crypto)
6. Banking and payment identifiers
7. Government and personal identifiers
8. Network and technical identifiers
9. Money, volumes and metrics
10. Dates and times
11. Free text
12. Images, logos and avatars
13. Realism checklist for tables

## 1. Organisations

- Invent names from neutral word pairs or coined words plus a category word: "Tidewater Exchange", "Brightmoor Custody", "Kestrel Pay", "Northlane Digital Assets", "Halden Vos Trust".
- Avoid names you recognise as real, names one letter away from a real brand ("Coinbaze", "Binanse"), and parody names. Near-misses still point at the real company.
- Vary the type to match the product. In fintech, for example: exchanges, custodians, payment providers, banks, brokers, wallet providers.
- Domain: derive from the name under a reserved TLD, e.g. `tidewater-exchange.example`.
- Jurisdictions and cities are real places (that is public geography); the entity in them is invented.
- Keep each organisation's attributes fixed across the project: name, domain, jurisdiction, type.

## 2. People

- Invent full names with varied origins and lengths. Include some that stress the layout: very long, hyphenated, single-name, non-Latin script.
- Do not use names of team members, customer contacts, the person you are working with, or public figures. Avoid joke names and celebrity lookalikes.
- Job titles are generic roles ("Compliance Officer", "Head of Operations"), not a real person's exact title at a real company.
- The signed-in user in a mockup is a fictional persona with its own name, email and avatar.

## 3. Contact details

- **Email**: `first.last@company.example`, or `@example.com`, `@example.org`, `@example.net`. These domains are reserved and can never receive mail. Never use gmail.com, outlook.com, a real company domain, or your own company's domain.
- **Web**: `https://company.example`, or `.test` for environments.
- **Phone**: use ranges reserved for fiction, or mask.
  - US/Canada: `+1 (xxx) 555-0100` through `555-0199`
  - UK landline: `+44 20 7946 0000` through `0999`; UK mobile: `+44 7700 900000` through `900999`
  - Other countries: mask the middle digits (`+351 ••• ••• 412`) since no reserved range can be assumed.
- **Postal address**: real city and country, invented street name and number ("18 Larkfield Row, Lisbon"). Do not use the address of a real office.

## 4. Crypto identifiers

Generate randomly every time. Never copy from a block explorer, documentation, a real record, or recall (famous addresses such as genesis or known exchange wallets are real data).

- **EVM address**: `0x` + 40 random hex characters. Checksum casing does not need to be valid.
- **Bitcoin address**: `bc1q` + random lowercase alphanumerics at realistic length; it does not need to pass checksum validation.
- **Solana / Tron / others**: random characters in the chain's alphabet at the right length and prefix.
- **Transaction hash**: `0x` + 64 random hex (EVM), or 64 random hex (Bitcoin).
- **In the UI**: truncate in the middle (`0x7a3f…d91c`) where the design allows. It reads naturally and reduces surface area.
- **ENS and similar names**: `tidewater.example`-style invented names, not real `.eth` names.
- **Asset tickers and chain names** are public and fine. Invented tokens are fine too when the design needs a long tail.
- **Block numbers and fees**: plausible invented values.

## 5. Compliance fields (fintech and crypto)

Keep this section if your product handles regulated payments or crypto transfers; delete it otherwise.

- **DID**: `did:web:company.example`, or `did:ethr:` + a generated address.
- **LEI**: 20 alphanumeric characters ending in `00`. Valid LEIs never end in `00`, so the value cannot match a registered entity.
- **Structured compliance payloads (for example IVMS101 for the Travel Rule)**: every field invented, including originator and beneficiary names, addresses, dates of birth, national identifiers and account numbers. Never adapt a real payload by swapping a few fields.
- **Risk scores, sanctions hits, screening results**: invented outcomes on invented entities. Never show a real person or organisation as flagged, sanctioned or high risk.
- **Regulators, regulations, list names** (FATF, MiCA, OFAC SDN list) are public and fine as labels.
- **Case, alert and transfer IDs**: generated; do not reuse the prefix-plus-number of a real case.

## 6. Banking and payment identifiers

- **IBAN**: correct country code and length, check digits `00` (never valid). Example pattern: `GB00 TIDE 0000 0012 3456 78`.
- **BIC / SWIFT**: invented code that you do not recognise as a real bank; mask if in doubt.
- **Account and routing numbers**: masked (`•••• 4821`) or clearly invented.
- **Card numbers**: published test numbers (`4242 4242 4242 4242`, `4111 1111 1111 1111`) or masked last four. Any expiry in the future, any CVC.
- **Invoice and payment references**: generated; follow the product's format, not a real sequence.

## 7. Government and personal identifiers

- Prefer masking: `•••-••-4821`, `P•••••321`.
- Where a full value must show, use a pattern that is invalid by design (US SSN starting `000`, for example).
- Dates of birth are invented and plausible for an adult.
- Never produce a value that would validate as a real national ID, passport or tax number.

## 8. Network and technical identifiers

- **IPv4**: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (reserved for documentation).
- **IPv6**: `2001:db8::/32`.
- **UUIDs and internal IDs**: freshly generated; never an ID from a real system, URL, log or ticket.
- **API keys, tokens, secrets, webhook URLs**: obviously fake (`test_key_xxxxxxxxxxxxxxxx`, `https://hooks.company.example/webhook`). Never paste a real key, even an expired one.
- **Usernames and handles**: invented; not real Slack, GitHub or social handles.

## 9. Money, volumes and metrics

- Invent all figures. Do not transcribe or round real numbers from a dashboard, board report, contract or conversation.
- Make them look natural: uneven digits, a realistic spread (a few large, many small), believable growth, occasional dips.
- Keep the arithmetic honest: rows sum to totals, percentages add up, charts match their tables.
- Scale to the product context so the design is tested at realistic magnitudes, without mirroring a specific customer's actuals.

## 10. Dates and times

- Use dates near the present so the mockup does not look stale, with realistic spread and ordering.
- Include time zones where the product shows them.
- Do not reproduce a real event timeline (a real incident, a real customer's onboarding dates).

## 11. Free text

- Notes, comments, rejection reasons, support messages and audit log entries are written fresh in a plausible voice.
- Do not paste or paraphrase real Slack threads, emails, tickets or call notes.
- Lorem ipsum is acceptable for long body text, but short UI data (names, statuses, reasons) should be meaningful so the design can be judged.

## 12. Images, logos and avatars

- **Company marks**: monograms or simple geometric shapes in neutral or brand-system colours.
- **People**: initials avatars, abstract illustrations or patterns. No photos of real people, including stock photos that could be mistaken for a colleague or customer.
- **Documents and attachments**: invented file names (`proof-of-address-sample.pdf`) and invented contents.
- **Screenshots inside mockups**: rebuilt with dummy data, not captured from production.

## 13. Realism checklist for tables

A dummy table should exercise the design. Aim to include:

- Every status the product supports, in a believable ratio
- At least one very long and one very short value per text column
- An empty or missing value where the product allows it
- Amounts across several orders of magnitude, with different assets or currencies
- Enough rows to show scrolling or pagination if the feature has it
- A non-Latin or accented name
- Sort order that makes sense for the default view
