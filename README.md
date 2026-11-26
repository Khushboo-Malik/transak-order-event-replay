# Order Webhook Replay Lab (unofficial concept for Transak)

Webhooks can arrive late, twice or out of order. This lab replays an order's events in a messy order and compares a naive "last event wins" handler with an idempotent, status-ranked one. It also flags orders that go quiet in a status that sends no webhook and suggests polling Get Order By ID. Simulated events only.

**Live:** https://khushboo-malik.github.io/transak-order-event-replay/

Rules: dedupe on (orderId, eventId, status); never let a lower-ranked status overwrite a higher one; terminal states are final; poll when an order is quiet past a threshold.

Plain HTML/JS. Built by Khushboo Malik.
