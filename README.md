# Marketplace Seller Copilot Safe

An open-source AI agent skill for selling physical items and sharing affiliate products without autopilot risk.

The goal is simple: let an AI assistant help with research, pricing, listing drafts, buyer-message summaries and negotiation options, while the human seller keeps control of publishing, replying, accepting offers, pickup times, payment confirmation and private information.

## Why this exists

Many marketplace automation demos promise that an agent can list, negotiate and close sales by itself. In real life, that can expose a home address, accept a bad offer, promise a pickup time the seller cannot keep, or fall for a payment scam.

This skill takes the safer path:

- Portuguese first when the seller works in Portuguese, then the exact English text for approval.
- No publishing, replying, negotiating, holding an item or promising pickup without explicit human approval.
- Honest photos and descriptions, including defects.
- Pricing from evidence: recent sold prices first, then nearby asking prices.
- Private floor price, home address, phone and payment details stay private.
- Scam checks for codes, external payment links, overpayment, gift cards, cheques and third-party pickup.
- Pickup day and time confirmed by the seller before anything is promised to a buyer.
- Affiliate links handled separately from physical items, using only the seller's exact link and the platform's delivery estimate.

## What is included

- `SKILL.md` — the reusable agent skill.
- `examples/listing-checkpoint.md` — a per-item checkpoint template.
- `examples/buyer-reply-approval.md` — a safe buyer-reply approval template.
- `CONTRIBUTING.md` — how to improve the skill.
- `LICENSE` — MIT license.

## How to use

Copy `SKILL.md` into your agent's skills folder, or paste it into your agent instructions. Then give the agent photos and facts about one item at a time.

Recommended workflow:

1. Create one checkpoint per item.
2. Price from sold evidence and nearby listings.
3. Draft the listing in the seller's language first.
4. Show the exact publishable text for approval.
5. Summarize buyer messages and draft one reply at a time.
6. Confirm pickup day, time, place and payment method with the seller.
7. Verify payment in the real account or marketplace record before handover.
8. Record final price, fees, transport cost and net proceeds.

## Safety rules

This skill does not authorize an agent to:

- publish, edit, delete or cross-post a listing without approval;
- reply to buyers or negotiate without approval;
- accept an offer, hold an item or promise pickup/delivery without approval;
- reveal a private floor price, home address, phone number or payment details;
- trust a screenshot, email claim or buyer-supplied link as proof of payment;
- place or pay for an affiliate order in the seller's or client's name without explicit approval for that exact order.

## License

MIT. See `LICENSE`.
