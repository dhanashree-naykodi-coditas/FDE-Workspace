# Spike S-1 (logic part only): offline action queue

Run: 2026-12-22 · Approval: DEC-041 · Result: **Logic passes; device part not done** · Proposed decision (not recorded): keep the design of overview section 6 and M1-FR-021 as written.

**Question:** does the rule "each action has a key and a per-rider sequence number; the server applies each key once and in sequence" give the right final state when messages are lost, duplicated and reordered?

**Setup (throwaway):** a small simulation, no dependencies, 2,000 random trials. A rider with 3 to 6 tasks (some delivered, some handed over at reception, some failed and returned). Each action is saved on the phone, then sent; 40 percent of sends are lost, 30 percent are delivered twice, 20 percent of replies are lost so the client resends, and the order is shuffled. The client shows "saved on phone", "received", or "not sent, retrying" after repeated failures.

**Result:** 2,000 trials, 0 failures: every action ended "received", every task reached the expected state, and no key was applied twice. A gap in the sequence is held until the missing action arrives.

**Shows:** the design satisfies M1-FR-021 and gives the three statuses of DEC-027 for the logic.
**Does not show (still to do):** background sending when the app is closed or the phone is locked, battery use, the operating systems' limits, photo upload after its action, and a real basement test. These need a phone and the S-2 app. Also not shown: a task reassigned while the rider was offline (decided by server state, overview section 6; needs a rule in M5's design).
