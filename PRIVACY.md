# Grouper r44 data and permissions

Grouper is an experimental local messaging companion, not an encrypted messaging service. There is no Grouper backend, analytics endpoint, advertising SDK or user-account login in the reviewed r44 code. This documents the application itself, not the separate operating system, mobile carrier, GitHub, or native applications.

## On-device data

- Grouper reads available recent stock communication history through the existing OS permission and a read-only SQLite connection. It does not write the stock Messages database. The app's own database stores its own number, exact group members, locally submitted text/captions and send-attempt state; private app storage also holds imported name labels, drafts, titles, pins, mute and local-unread settings, and the saved local updater address and independent reading-display and message-layout preferences.
- Contact name matching uses phone/contact access when available. A People vCard share is previewed and requires explicit saving of accepted name/number labels. The app does not upload contacts to a Grouper service.
- Image selection and history viewers read permitted image data for the selected conversation or attachment; visible thumbnails use bounded in-memory providers. Any photo explicitly sent through MMS leaves the device via the carrier. The app does not need arbitrary file access.
- Local app data is not an independently encrypted vault. Someone with access to the unlocked phone or app storage may be able to see it. Protect the phone and do not assume data survives uninstall or reset.
- Optional local SMS alerts and login activation are controlled in Alerts; they can expose alert information in the OS event/notification interface. Stock Messages notification behavior is not controlled by Grouper.

## Network activity

- Explicit direct/group MMS submission uses the existing mobile data route to the T-Mobile US carrier MMS endpoint. The carrier sees the recipient roster and payload needed to deliver it. That carrier transaction uses standard MMS over HTTP on the carrier route; it is not end-to-end encrypted. SMS composition handoff uses stock Messages, and normal carrier charges may apply.
- A user-initiated online update checks the fixed public Grouper Releases GitHub address using HTTPS, and can fetch signed metadata and a verified RPM. GitHub and its release CDN receive ordinary network/request metadata such as IP address, user-agent and requested asset. No message, contact or SIM data is included in the update request. The updater does not use an account, cookies or automatic background polling. A read-only package revision marker can refresh when Grouper becomes active and when About & updates opens; this local display operation sends no network request.
- A user-initiated local check accesses the saved/entered private IPv4 host over HTTP on port 8765. The manifest signature and RPM SHA-256 are verified before a user-controlled native installer handoff. Local-network HTTP itself is not encrypted; access is intended for a trusted private network.
- The explicit cellular diagnostic can perform DNS and TCP reachability checks to the same carrier endpoint without an MMS payload. It uses a temporary ConnMan session and does not toggle the phone's global Wi-Fi or mobile-data settings.

## Requested Sailjail permissions

| Permission | Purpose |
| --- | --- |
| CommunicationHistory | Read stock SMS/MMS history where allowed |
| Internet | Carrier MMS, explicit diagnostics and signed update retrieval |
| Pictures | Select photos and display permitted conversation image parts |
| MediaIndexing | Use supported native image/media selection |
| Contacts | Resolve available native contact labels; fallback to explicit share |

The normal application additionally uses Qt/Sailfish system interfaces for local UI, notifications and SMS composer handoff. Its optional login service is conditional on the app's own opt-in marker. It does not request root, install a daemon with elevated privileges, or silently install updates.

The Help & diagnostics page shows only coarse local readiness, app revision, last ordinary history-read availability and explicit network-check results. It makes no automatic diagnostic request, includes no personal identifiers or message content, and does not upload a report. Revision 40 adds an explicit Carrier check: it reads bounded existing ConnMan cellular service Type/State/Name values, reduces the provider name to a fixed label or unclear category, and requests only root oFono interface metadata without starting the service. SIM identity, APN properties, credentials, and modem/context enumeration are not requested; access and compatibility remain unverified. The result is volatile. Copy report explicitly places only the coarse result, revision and readiness categories on the system clipboard. No automatic upload; review before sharing.

## Support

Report only synthetic or redacted information in public issues. Do not share private conversations, names, contact numbers, SIM/device identifiers, images, network credentials, logs with personal data, or the update signing private key. We cannot guarantee privacy or compatibility behavior of the OS, carrier or third-party services.

Revision 39’s conversation viewport anchor is transient in-process state using already-loaded native event or local attempt identity. It adds no storage, telemetry, upload or transport.

Revision 41 persists an app-private attempt UUID, intended own number and recipient roster, attachment flag, available historical account/roster and subscription hash, and a fixed submission diagnostic with each new outbox attempt. These serve local continuity investigation; no raw subscriber ID, message PDU or carrier response is added. Existing outbox data is not backfilled or removed. The explicit History check reads only the latest new attempt and bounded read-only stock history evidence. It reports fixed categories, not message bodies, native IDs, tokens, subscriber IDs or phone numbers. No stock writes, read report emission, diagnostic upload, additional permissions or automatic transmission.

Revision 42 adds fixed transient route-failure categories and a bounded one-time cellular connection recovery during a user-initiated MMS attempt, only before possible request issuance and after confirmed session cleanup. It preserves the existing private attempt and transaction; no background resend or new carrier route. The expanded History check scans bounded native conversation evidence read-only and reports categories without raw stored addresses, IDs or content. No expanded permissions or native history writeback.

Revision 43 splits the previous generic native-history ambiguity label into fixed categories for competing or malformed conversation records and existing scan bounds. The diagnostic continues to read the latest recorded attempt only, with a bounded read-only stock-history query; it does not send, synchronize, write native records, upload diagnostics, expose raw identifiers or verify the current SIM. No permissions, storage schema, updater trust or carrier transport changes.

Revision 44 adds bounded aggregate comparisons of competing matching native conversations. Counts reflect a completed roster scan; the follow-up comparison is capped at 16 candidates and 512 eligible MMS events. It reports historical binding, incoming envelope projection and pending read-report observations where available. Native identifiers and header fields stay in query scope; no message bodies, timestamps, attachment contents or raw identities are exposed or used to select a thread. Incoming categories may overlap. No stock writes, merge, retransmission, new permissions or current SIM proof. The report is volatile and local.
