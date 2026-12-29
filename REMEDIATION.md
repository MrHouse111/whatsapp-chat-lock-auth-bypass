# Defensive Remediation Architecture for Protected Thread Pickers

## Root Design Principle

Any secondary intent surface (such as internal `Share`, `Forward`, or OS-level `ChooserTargetService` endpoints) must query the same access-control policy layer as the primary conversation index:

1. **Index Filtering:** Exclude `isChatLocked == true` threads from unauthenticated recipient pickers by default across mobile and linked companion clients.
2. **Explicit Unlock Gate:** Require successful biometric or PIN verification before hydrating locked contact metadata or dispatching outbound media payloads into a protected thread.
3. **Companion Device Parity:** Enforce identical visibility constraints on linked desktop sessions where local biometric unlock is unavailable.