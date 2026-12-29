# WhatsApp Chat Lock Cross-Platform Authentication Bypass (Meta Bug Bounty Report #122212540058251853)

Public technical advisory, architectural root-cause analysis, and archived vendor triage record for a cross-platform authentication and authorization bypass in **WhatsApp** (`Android` and `Windows Desktop` clients), independently discovered and responsibly disclosed through the **Meta Bug Bounty (Whitehat)** program.

> **Disclosure Notice:** This repository documents a historical vulnerability reported to Meta Security on August 7, 2025 under reference ID `122212540058251853` and subsequently remediated upstream in production WhatsApp releases. All materials are published strictly for defensive application-security engineering and portfolio verification.

---

## 1. Advisory Metadata

| Field | Verified Record |
| :--- | :--- |
| **Advisory ID** | `META-WB-122212540058251853` |
| **Meta Report Reference** | `122212540058251853` |
| **Report Title** | `WhatsApp Chat Lock Bypass via Share Function (No Authentication Required)` |
| **Security Researcher** | **Dusan Balesevic** (Meta Whitehat Researcher Account: `Mark House` / `@MrHouse111`) |
| **Vendor** | Meta Platforms, Inc. (WhatsApp Client Security) |
| **Vulnerability Class** | Cross-Platform Authentication & Authorization Bypass |
| **CWE Mapping** | `CWE-287` (Improper Authentication), `CWE-863` (Incorrect Authorization), `CWE-200` (Exposure of Sensitive Information to an Unauthorized Actor) |
| **Tested Mobile Environment** | WhatsApp for Android (Stable release, August 2025) on Samsung Galaxy A54 (`Android 15`, PIN & biometric fingerprint Chat Lock enabled) |
| **Tested Desktop Environment** | WhatsApp Desktop for Windows (Stable release, August 2025) on `Windows 11` (linked companion session) |
| **Vendor Triage & Bounty Award** | Triaged by Meta Security on August 7, 2025; patched upstream in production WhatsApp releases; **$2,000 USD** (`2000$`) Bug Bounty awarded |

---

## 2. Executive Technical Summary

WhatsApp introduced **Chat Lock** to protect sensitive conversations behind device-level biometric authentication (fingerprint / face unlock) or a dedicated secret PIN. When a user places a conversation inside the Locked Chats container, the client enforces three security invariants across normal navigation:

1. **Index Concealment:** The thread is removed from the main conversation list so casual or temporary observers with physical access to an unlocked device cannot see that a conversation with that contact exists.
2. **Search Suppression:** Global contact and message search queries suppress locked threads unless the user first completes a biometric or PIN challenge.
3. **Write & Read Gating:** Opening the thread history or dispatching new messages to the locked thread requires explicit unlock verification.

During security testing of WhatsApp's cross-component intent and media-forwarding surfaces in August 2025, an authorization gap was identified in the internal **Media Share / Forward Recipient Picker** on both **WhatsApp for Android** and **WhatsApp Desktop (Windows 11)**.

Specifically, while the primary conversation list and global search view enforced the `Chat Lock` policy gate, the recipient search index invoked during a media `Forward` or `Share` operation queried the underlying contact/thread store **without filtering locked JIDs and without triggering a biometric or PIN prompt**. As a result, an unauthorized party with brief physical access to an unlocked phone or a linked desktop workstation could:

- **Enumerate hidden locked contacts** in cleartext by typing partial names or characters into the Forward recipient search bar.
- **Inject arbitrary media and messages** directly into PIN/biometric-locked threads without ever authenticating.

---

## 3. Architectural Root-Cause Analysis

In modern messaging clients, protected thread state (`isChatLocked == true`) is typically stored as metadata on the local SQLite thread/chat record (for example, `chat_lock_state` or folder assignment inside local client storage) and synchronized across companion devices via multi-device state sync.

When application security controls are enforced at the **View / Activity layer** rather than inside the **Data Access / Policy Repository layer**, secondary UI entry points frequently bypass the guard:

```text
EXPECTED ACCESS PATH (MAIN CONVERSATION LIST & GLOBAL SEARCH)
=============================================================
[User Opens Locked Folder / Global Search]
                  |
                  v
     +--------------------------+
     |  ChatLockPolicyEnforcer  | ---> Checks thread.isLocked
     +--------------------------+
                  |
         (Locked == true)
                  v
     +--------------------------+
     | BiometricPrompt / PIN UI | ---> Blocks until verified
     +--------------------------+
                  |
         (Auth Succeeded)
                  v
     [Thread Hydrated / Writable]


VULNERABLE ACCESS PATH (MEDIA SHARE / FORWARD RECIPIENT PICKER)
===============================================================
[Unlocked Thread Media Item] -> [Tap "Forward" or "Share"]
                                            |
                                            v
                             +------------------------------+
                             | ForwardPicker / Share Target |
                             +------------------------------+
                                            |
                      (Queries raw contact/chat index directly;
                       no isLocked filter, no BiometricPrompt)
                                            |
                                            v
                             +------------------------------+
                             | Locked Contact Exposed in UI |
                             +------------------------------+
                                            |
                                  (Select & Tap Send)
                                            v
                             +------------------------------+
                             | Message Pipeline Dispatches  |
                             | Payload into Locked Thread   |
                             +------------------------------+
```

### Companion Desktop Parity Failure (Windows 11)

The severity of the flaw was amplified on **WhatsApp Desktop for Windows 11**. Even in configurations where locked chats were hidden from the companion desktop sidebar or lacked local biometric unlock parity, invoking **Forward** on any image or document inside the desktop client queried the synchronized contact/chat table, revealed the locked contact, and allowed unauthenticated message dispatch from the PC.

---

## 4. Threat Model & Security Impact

1. **Privacy Boundary Collapse (Contact Enumeration):** For journalists, executives, legal professionals, and high-risk users relying on Chat Lock to conceal the existence of sensitive contacts on shared or inspected devices, the Forward search bar acted as a zero-authentication oracle revealing exactly which contacts were present on the account.
2. **Unauthorized Thread Tampering / Social Engineering:** An attacker with brief access to an unattended workstation running WhatsApp Desktop (or a borrowed unlocked phone) could send files, links, or images to protected contacts impersonating the device owner without knowing the Chat Lock PIN or possessing biometric credentials.
3. **Cross-Platform Persistence:** Because the flaw existed independently in both the Android client picker and the Windows Desktop companion client, locking down the mobile handset did not protect the user if a linked desktop session remained open.

---

## 5. Step-by-Step Reproduction Procedure (Historical Builds - August 2025)

### A. Android Client (`Samsung Galaxy A54`, `Android 15`, WhatsApp Stable Build - Aug 2025)

1. Open WhatsApp on Android 15 and enable **Chat Lock** on a target conversation using biometric fingerprint or PIN protection.
2. Return to the primary WhatsApp home screen and confirm that:
   - the target conversation no longer appears in the main chat list, and
   - searching for the contact in the top search bar requires unlocking Locked Chats.
3. Open any regular, unlocked chat that contains at least one media item (photo or document).
4. Long-press or open the media item and select **Forward** (or invoke the internal WhatsApp **Share** flow).
5. In the **Send to... / Forward to...** search input, type the name of the locked contact.
6. **Result:** The hidden locked contact is returned in the picker results list.
7. Select the locked contact and tap **Send**.
8. **Result:** The payload is transmitted directly into the locked conversation **without any PIN or fingerprint prompt**.

### B. Windows Companion Client (`Windows 11`, WhatsApp Desktop Stable Build - Aug 2025)

1. Open WhatsApp Desktop on Windows 11 linked to the same WhatsApp account.
2. Confirm that the locked conversation cannot be opened directly without authentication.
3. Locate any media file inside an unlocked conversation and click **Forward**.
4. Enter the locked contact's name in the forwarding modal search box.
5. **Result:** The locked contact is listed, selectable, and receives the forwarded media payload immediately with **zero authentication challenge**.

---

## 6. Defensive Remediation Architecture

Eliminating cross-component authentication bypasses in multi-surface messaging clients requires enforcing thread protection inside the core repository and dispatch layers rather than individual UI screens:

1. **Repository-Level Query Filtering:** All contact and thread search providers (`ForwardRecipientDataSource`, OS `DirectShare` / `ShortcutManager` publishers, media pickers, and companion desktop search selectors) must exclude `isLocked == true` records by default unless an active, time-bounded `UnlockedSessionToken` is present in memory.
2. **Dispatch-Layer Guardrail:** The outbound message queue (`SendMessageUseCase` / `MediaForwardDispatcher`) must assert `assertThreadUnlocked(targetJid, authToken)` prior to serializing and encrypting an outbound stanza for any locked JID.
3. **OS Share-Sheet Hygiene:** Android `ShortcutInfo` / `SharingShortcuts` caches must purge any shortcut associated with a JID the instant `Chat Lock` is toggled on, preventing the operating system share sheet from leaking locked contact avatars.
4. **Companion Client Parity:** Linked desktop and web clients must apply identical `isLocked` visibility masks across forwarding modals, global search, and keyboard shortcut navigation.

---

## 7. Repository Contents & Verification Artifacts

```text
whatsapp-chat-lock-auth-bypass/
|-- README.md                                              # Full technical advisory & root-cause analysis
|-- REMEDIATION.md                                         # Defensive authorization architecture notes
|-- advisory/
|   `-- ADVISORY-122212540058251853.json                   # Machine-readable vulnerability metadata (JSON)
`-- evidence/
    `-- meta_bug_bounty_report_122212540058251853.html     # Official Meta Bug Bounty Researcher Data export
```

### Inspecting the Archived Meta Bug Bounty Export

The file [`evidence/meta_bug_bounty_report_122212540058251853.html`](evidence/meta_bug_bounty_report_122212540058251853.html) is the unaltered researcher data export generated directly by Meta (`Your information as a researcher in the Bug Bounty program`) on **August 24, 2025 at 07:19 UTC+02:00** under researcher profile `Mark House`.

It contains:
- Official Meta submission reference **`122212540058251853`** (`07 Aug 2025, 11:30:40 AM`).
- Official Meta Whitehat triage portal reference (`https://www.facebook.com/whitehat/additional_information_form/122212540058251853/`).
- Confirmation of initial security evaluation by a Meta Security team member (`07 Aug 2025, 08:55:35 PM`).
- Initial submission and triage snapshot (`Status: New`, exported on August 24, 2025 prior to final **$2,000 USD** bounty payout closure and subsequent deactivation of the legacy `Mark House` Facebook account).

---

## 8. Disclosure Timeline

- **2025-08-07 11:30 UTC+2:** Vulnerability documented and submitted to Meta Security (`Report #122212540058251853`).
- **2025-08-07 11:36 UTC+2:** Automated Meta Whitehat triage form requested and completed for authentication/lock bypass classification.
- **2025-08-07 20:55 UTC+2:** Meta Security engineer confirmed manual initial evaluation (`"Hi Mark, A member of Meta's security team has seen your report and performed an initial evaluation..."`).
- **2025-08-24 07:19 UTC+2:** Initial Meta Bug Bounty Researcher Data HTML archive exported prior to closing the legacy researcher Facebook account.
- **Post-Remediation & Bounty Award:** Vulnerability patched upstream in WhatsApp production builds; **$2,000 USD** (`2000$`) Meta Bug Bounty awarded.

---

## Author

**Dusan Balesevic**  
AI & Security Systems Engineer (Developer & Security Handle: `Mark House` / `@MrHouse111`)  
- Portfolio: [https://dusan-balesevic.vercel.app](https://dusan-balesevic.vercel.app)  
- Contact: [dusanbalesevic7@gmail.com](mailto:dusanbalesevic7@gmail.com)
