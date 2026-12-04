# PROOFLOOP: paying-customer forensic audit, 2026-11-07

The whole buyer journey walked against the live site (cainstudio.online) as a stranger arriving from LinkedIn:
landing page → "Run it" verification → Stripe checkout → intake → private order page → operator delivery →
evidence bundle → offline verification. Each grade comes from a command that was run, not from reading copy.

## Grades

| Stage | Before | After this pass | What decided it |
|---|---|---|---|
| 1. LinkedIn landing (`/linkedin.html`) | A- | A- | Clear headline, six stages, each linked to a live artifact. Long global nav (100+ links) dilutes it. |
| 2. "Don't believe this page. Run it." | B | **A** | Record check passed (0.13 s, `ALL RECORDS VALID`; one changed byte gives `TAMPERED OR INVALID`). **But the bundled verifier never read `quorum-receipt.json`: editing or deleting it still printed `ALL RECORDS VALID`.** The receipt's own verifier needed two extra files the bundle didn't mention. Now the page has the 3 receipt commands; pasted into a clean directory they end in `NOTARIZED` (14 PASS), and a changed digest gives `NOT_VERIFIED`. |
| 3. Stripe checkout | A- | A- | All 3 payment links return 200. I could not read the post-payment redirect (Stripe API read blocked in this session). |
| 4. Intake (`/loop-paid.html`, `POST /loop/orders`) | B+ | A- | Stripe check on the server; unpaid, wrong-product, fake and replayed sessions are refused; path traversal gives 404; the token is 192-bit and kept in the URL fragment. **The sales page said "reply to the Stripe receipt with the file" while the intake page said "no email needed".** Now both say the same thing. |
| 5. Private order page | B | A- | Nothing told the buyer to save the link, and we never email it. Now there is a "Save this page now" notice and a copy button. |
| 6. Operations: does anyone know an order arrived? | **D** | B (A- once deployed) | **No alert existed.** A paid order or a customer message sat unseen until someone ran `orders list`, while the 48-hour clock ran. Now the owner gets an email (existing owner-made `mail.env`) and a line in `order-alerts.log` for every paid order, customer message and test approval. **Needs the gateway deploy.** |
| 7. Delivery integrity (`keystone.orders deliver`) | B | **A** | `deliver` checked that the bundle verified and the verdict was `VERIFIED_FIX`. It did not check that the record proved *this customer's file* against *this customer's approved test*: the old test passed by copying an unrelated live record into an order. Now it refuses a different file, a different test, a missing approval, and a receipt that does not notarize this exact `record_hash` under the pinned cluster. Live on the host as soon as the operator runs it. |
| 8. What the customer can check in their bundle | B- | **A** | The bundle held the model's test code but only a hash of the independent test, so the customer could not read or re-run the test that judged the fix. Customer bundles now carry `acceptance_test.py` (hash-bound to the signed record), both receipt verifiers, and `VERIFY.md` with every command and its expected output. |
| 9. Track record | C | C | No real paid order has gone through yet (the order directory does not exist on the host). The first customer will be the first live run. |

**Overall: B+ now, A- after the owner steps below.** I am not giving A+++. That grade needs a real customer's
order delivered on time and verified on their machine, and that hasn't happened yet. This pass removed every
defect I found that the code could fix.

## Shipped (same day)

Committed 4da1d8e23, 052c3c1cf (MCPGate IP fixes, 40 tests), 0233cbd19. **DEPLOYED deploy/20261107T122642Z**
(rolling, both gateway instances healthy), so order alerts are live. Also shipped: the public sample bundle now
carries its independent test, both receipt verifiers and VERIFY.md (a check from a clean directory gives ALL RECORDS
VALID, MATCH, NOTARIZED; the test fails on the original and passes on the fix; same hash served by all 3 sites);
clawx.click loop pages forward to cainstudio with the query and #token kept; the "Hi Vincent" mail greeting was removed.
Owner steps 1 and the sample/clawx/name open items below are done.

## Fixed in this pass

- `keystone/orders.py`: owner alerts; delivery bound to the order's file, approved test and receipt; customer
  bundle includes `acceptance_test.py`, `verify_qaas_receipt.py`, `verify_pbft_qc_bundle.py`, `VERIFY.md`.
- `tests/test_loop_orders.py`: 21 tests, with real signed runs in the bubblewrap sandbox under a throwaway key
  (no copied live records). Wrong-file, wrong-test, unapproved-test, receipt binding and alert tests.
  27/27 pass together with `test_keystone_customer_journey.py`.
- `platform-gateway/frontend/linkedin.html`: consistent post-payment instructions, plus the receipt check commands
  (live on save).
- `platform-gateway/frontend/loop-order.html` + `loop-order.js`: save-your-link notice and copy button, and the
  verify hint points to `VERIFY.md` (live on save).
- `scripts/linkedin_campaign/verify_claims.py`: the ledger claim no longer hard-codes 9 records (the live ledger has
  11), and the bundle check pins the published key instead of the key inside the ZIP. `--full` result: **25/25 GO**.

## Owner steps, in order (to reach A-)

1. Commit the files above and run the gateway rolling deploy at load below 8, so order alerts go live.
2. Send yourself one test alert and confirm it arrives:
   `python3 -c "from keystone import orders; orders._alert_owner('PROOFLOOP alert test','ok', smtp_factory=None)"`
   (it sends in a background thread, so add `; import time; time.sleep(5)`).
3. `python3 scripts/falsework/stripe_pilot_redirect.py` (dry run), then `--apply`, so buyers land on the intake page
   with their checkout ID.
4. Buy the $500 pilot with your own card and take it end to end: intake → `propose-test` → approve → `keystone.run
   customer ... --ledger <order ledger>` → `deliver` → download → follow `VERIFY.md` on another machine → refund.
   This is the only way to prove the whole path before a stranger pays.

## Open items (not fixed here)

- **Email-only order claim (medium).** Without the checkout ID, anyone who knows a payer's email can claim that
  payer's order first. After step 3, either turn the email fallback off or also require the Stripe receipt number.
- The public sample bundle (2026-11-05) still has only the hash of its reference test. The next published sample
  should be a customer-style bundle with `acceptance_test.py` and `VERIFY.md`.
- `clawx.click/keystone-loop.html` and `/loop-paid.html` return 404 (Traefik route, owner). LinkedIn links go to
  cainstudio.online, so buyers are not affected.
- The global nav and footer still link to `/founder.html` and personal LinkedIn profiles, which conflicts with the
  2026-11-07 no-names directive for public pages.
- FALSEWORK's held-out recall is about half, with no false alarms (round 3). The pilot is a service with a person
  reviewing every finding, so this limits self-serve, not the $500 pilot.
