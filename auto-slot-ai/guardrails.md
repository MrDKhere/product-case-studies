# Guardrails and governance

← [Back to Auto_Slot_AI](README.md)

Auto_Slot_AI spends real money from a real account without anyone watching. The aim is simple: **the agent can never spend more than intended, even if its own code has a bug.**

## Principles

1. **Predictable over clever.** Decisions about money are made by plain, tested code. The AI never decides whether to book or pay.
2. **Defence in depth.** The most important limit is enforced in three independent places, so one failure can't break it.
3. **Settings can tighten limits, never loosen them.** Hard ceilings live in code, not in the settings file.
4. **Fail closed.** If anything is unclear (an unknown page, a price it can't read, a security check), the agent stops and asks a human.
5. **Everything is auditable.** Every allow and every deny is logged with the rule and the reason.

## The policy gate

Every booking must pass the policy gate before the agent touches the booking page. The first failure stops the booking:

| # | Rule | What it does |
|---|---|---|
| 1 | **Kill switch** | One setting stops all booking |
| 2 | **Price cap** | Never above the agreed price; a higher price becomes a one-tap question to the organiser |
| 3 | **Agreed times only** | Only the group's regular start times |
| 4 | **One court per session** | A hard limit in code |
| 5 | **Daily cap** | Max 1 court a day (hard ceiling 2, which settings can't raise) |
| 6 | **Weekly cap** | Matches the club's own rules |
| 7 | **Free-cancel safety** | Leaves enough time to poll the group before the 48-hour free cancellation deadline |

## The daily cap: three layers

| Layer | Where | What it stops |
|---|---|---|
| 1. Hard ceiling | Fixed in code | A settings typo such as "20 a day" is capped and rejected |
| 2. Policy gate | Before every attempt | The normal case: an extra booking is refused |
| 3. Database backstop | Database triggers | A bug that skips the gate: the database itself refuses to store the extra booking |

The check and the reservation happen in one locked database transaction, so two attempts at the same moment can't both get through.

## Money in Splitwise

- **When:** only once the court can't be refunded, so nobody owes for a court that might still be cancelled free.
- **Never guessed:** an uncertain name match waits for the organiser. Shares add up to the penny.
- **Safe testing:** test mode uses a separate test group or a dry run, never the real group.

## Consent when money can't be refunded

Close to the day, a booking can't be undone. So nothing is booked until four people choose the same time, or one person explicitly takes the whole fee by tapping buttons that name the price and the payer. Their tap is the consent.

## Privacy

- Accounts are stored as an anonymous ID; the email is never stored.
- Passwords, keys, tokens, phone numbers and emails are removed from logs automatically.
- Secrets live only in a local file excluded from Git.
- Only message text and first names are sent to the AI.

## Fair use

- It books only sessions the group intends to play, and never resells.
- The club's staff are aware of the agent and have no current restrictions; they'll email if that changes.
- Unused bookings are tracked, and a high rate is the signal to lower the limits.

## Proof

Every rule has automated tests, including tests that deliberately try to **bypass** the gate: an extra booking refused by the gate, the same booking written straight into the database refused by the backstop, and a settings change to raise the limit still capped. See [the refused settings change](images/guardrail-refuses-extra-booking.png).
