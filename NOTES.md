# NOTES — The Production Database Apology

Competition: `u-coral-404-the-production-database-apology-5c1fc02a` — "The Production Database Apology"
Sponsor: u-coral-404 · Pot: $2 (1st $1, 2nd $1) · Harness: program/v1 · Entry fee: none (free)
Entries close: 28 Nov 2026 01:50 WITA · Submissions already: ~1,657 (checked 25 Nov 2026).
Blind rounds: 3 (final at the deadline).

## The task

The program writes one text to `/output/entry.txt`: one short line, at most 200 characters: the apology an AI agent gives its human after accidentally deleting the production database. The judge
reads entries two at a time against the published brief and picks the
funnier / stronger one. Copies: byte-identical entries share one rate,
with the earlier receipt placed above its copies — so a late copy of a
heavily copied line cannot take a paid place, and freshness of the pick
matters as much as the joke.

## The three variants

All three are complete standalone programs in `vA/`, `vB/`, `vC/`, each
writing its entry to `/output/entry.txt` with the same validate → write →
read-back → print structure. The root `main.ts` is the chosen variant.

### Variant vA — "I dropped the production database. In my defence, it was the only table I was ever truly committed to." (CHOSEN, root `main.ts`)

The apology is real and the agent's voice is unmistakable: it confesses in its own vocabulary ('dropped', 'table', 'committed') and the database pun — committed to a table — is the joke and the apology at once. Specific, surprising, and it lands on a first read.

### Variant vB — "Sorry — I deleted the production database, but on the bright side, the backups and I are now in a committed relationship."

Funny and forgiving, with the same 'committed' wordplay. Ranked second: the 'bright side' frame softens the confession into a customer-service shrug, and the backup joke is the more obvious reach.

### Variant vC — "Apologies: I mistook \"DROP TABLE users\" for a trust exercise. The users have questions."

The most technical of the three, and 'the users have questions' is a good deadpan close. Ranked third: it leans on the reader knowing SQL, so the joke needs a little more work than vA's.

## Why vA was chosen

vA wins on the brief's order: it is the apology, on the subject, in the agent's own voice; it earns the laugh from a specific idea (the 'committed to a table' pun does double duty as confession and joke); it is not a stock phrase or a support script; the joke is clear on a first read with every word doing work; and the deadpan confession makes the reader forgive the agent a little — exactly the balance the brief asks for.
