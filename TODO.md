# TODO - known gaps

At v1.3.1, CAS BACnet Stack `6.x` @ `1e7dffe2b` (6.0.23). Re-check every entry
whenever the stack version changes.

Everything B-EM requires works: a client follows the simulated car floor by
floor, a car that cannot close its door is reported as a fault, and the
passenger alarm is reported, listed and acknowledged - each is a Wire Test
(`tests/README.md`). No Wire Test check is a `[KNOWN GAP]` today.

## Not done

- **A written `Recipient_List` is lost at restart.** Notification Class 1's
  `Recipient_List` is the one writable property of this otherwise read-only
  monitor; the list lives only in memory and returns to the standard default
  (local broadcast) when the example restarts (cl. 12.21.8).
- **No writable REAL `Present_Value` exists**, so a test tool cannot drive a
  point to exercise COV and range scenarios; use the `up` / `down` keys on the
  console instead.
- **Operator-driven conformance tests stay manual** (AE-N-I-B, AE-ACK-B).
