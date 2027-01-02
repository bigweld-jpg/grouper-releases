# Grouper: compatibility and known limitations

Last reviewed: January 1, 2027. Applies to experimental release 0.2.13-r44, with physical evidence from earlier revisions. Revision-specific statements will be updated when new releases have actually been tested.

Grouper is an independent native group MMS companion for the Commodore Callback 8020. It is not a carrier activation tool, a replacement operating system, a stock Messages patch, or an official Commodore/Jolla product.

## Read this before installing

**The phone must already have working, properly provisioned cellular service.** Grouper cannot transfer or activate a SIM/eSIM or phone number, register an unapproved phone with a carrier, enable VoLTE, override a carrier device allowlist, repair account provisioning, or change what the phone's firmware permits. A phone can have the right frequencies and still lack carrier approval. Having working calls or SMS also does not prove MMS works.

If your phone cannot get service or shows an unrecognized SIM, resolve that with your carrier and Commodore first. If a normal one-to-one picture MMS cannot be received in stock Messages, verify the carrier's MMS settings and service first. Grouper can still present qualifying incoming group records that stock Messages does not display together. Grouper cannot retrieve messages that the stock telephony stack never received or made available to it. Do not delete your existing APN, modify system files, bypass permissions, change your IMEI, or activate/switch networks just to try Grouper.

Check [Commodore's carrier compatibility page][1] for the latest device status. The status below is a dated snapshot, not a promise of future approval.

## US carrier compatibility

| Carrier | What Commodore says about the phone | What Grouper has demonstrated |
| --- | --- | --- |
| T-Mobile US | Commodore lists the network as compatible. | Maintainer handset test: group MMS sending/reception, new group, photo MMS, manual retry of a definitely unsubmitted message, and carrier connection while Wi-Fi remains on. |
| Commodore Mobile US | Commodore lists its service as compatible. | Not yet tested as an independent carrier/plan configuration in Grouper. |
| Other T-Mobile-network providers (MVNOs) | Commodore lists T-Mobile-based networks, but specific account and plan behavior may differ. | Not verified individually. Do not infer Grouper MMS support from a working SIM or T-Mobile ownership of the underlying network. |
| AT&T | Network-wide device approval still pending as of January 1, 2027. | Direct Grouper MMS unsupported/unverified. A different MMS configuration and proxy may be required. |
| Verizon | Network-wide device approval still pending as of January 1, 2027. | Direct Grouper MMS unsupported/unverified. Published reference profiles differ in endpoint and may require a distinct MMS data context. |
| International networks or roaming | Refer to the vendor's compatibility checker for the actual country/carrier. | Unverified; current direct MMS implementation supports the particular T-Mobile US route and supported US/Canada-form addresses, not global carrier profiles. |

Even if a particular AT&T or Verizon customer gets ordinary service while network-wide approval is pending, that is only a result for that customer. That does not mean the phone is universally approved or that Grouper works on it. Conversely, Grouper cannot remedy missing carrier authorization. Ask your carrier about legitimate device provisioning; don't rely on claims that an unverified workaround will work.

## What Grouper does, and why the limitations exist

There are three separate things to establish: (1) the phone and SIM work on the network; (2) the system telephony stack receives and stores messages; (3) Grouper can read the relevant history and submit MMS through a verified carrier route.

| Feature | Current behavior | Why / remaining gap |
| --- | --- | --- |
| Existing group MMS | Grouper can display admitted group records and reply to a complete verified roster. | Stock reception is still required. Missing, incomplete, ambiguous, or inaccessible history is not reconstructed. |
| New group MMS | Create a local group of 2–8 distinct supported US/Canada-form numbers, review members, then explicitly send. | New-group sending requires recent unambiguous incoming MMS subscription evidence. A group may be created locally without being delivered; the full range of group sizes/carriers is not handset-tested. |
| Direct MMS and photos | Send text as MMS and attach supported photos via the current T-Mobile route. | Photos are not the same as general file, video or arbitrary attachment support. Access to received inline images depends on permitted system records and files. |
| SMS | Recent readable native SMS appears alongside MMS. SMS in Messages opens a stock draft for the owner to send. | On the tested Callback firmware, earlier attempts to send SMS directly under ordinary app permissions were denied. Grouper uses a supported handoff, not privileged telephony access. |
| Grouper/stock Messages synchronization | Reads eligible stock history, stores Grouper outgoing attempts separately. | A Grouper-sent reply can be missing from Messages. Messages may show a partial conversation. Stock outgoing SMS, qualifying direct MMS and exact group MMS events can be displayed where recorded and readable; r40 identifies outgoing native records by source; full bidirectional history, outgoing mirroring and system read-flag synchronization have not been achieved. The maintainer verified native outgoing SMS and Gallery-shared picture MMS projection in r40. Revision 41 added a read-only History check for exact native account/group evidence; r42 expanded diagnostic categories to cover number formatting, split and partial rosters, alternate account/type and ambiguity. Revision 43 differentiates specific ambiguity blockers and existing scan limits; r44 adds bounded aggregate evidence across competing native conversations. None mirrors sends. No direct stock-database writes. |
| Delivery status | Sent means carrier accepted the submitted MMS (not that every recipient received it). Not submitted marks a definite pre-submission failure. Unknown/uncertain results are treated conservatively. | No reliable per-recipient delivery/read receipt implementation. A manual retry is offered only for definitely unsubmitted eligible text. Revision 42 permits a single automatic cellular connection recovery for suitable transient failures before any possible request write, after confirmed cleanup. No automatic payload resend. |
| Contacts | Native labels may be available. The maintainer verified importing names via People sharing when the normal contacts backend returned no entries. | Sailjail permission and actual backend access are distinct. No privileged database access. Import is local matching to complete phone numbers, not automatic full address-book synchronization. |
| Wi-Fi/mobile data | The validated T-Mobile MMS path requests a temporary cellular session without turning off Wi-Fi. | Other carriers may require a different route including a proxy or dedicated MMS access point. A successful cellular check is a reachability test only, not a message send. |
| Alerts and privacy | Optional app-local unread indicators, conversation preferences and alerts. | These are not a promise that every background event or stock notification is mirrored. Grouper does not disable the stock alert system or provide cloud message backup/sync. |
| RCS/iMessage/third-party chat | Not implemented by Grouper. | This is carrier SMS/MMS history and group MMS, not a cloud bridge, Google Messages replacement, or multi-service messenger. |
| Updates | Project-signed manifest and exact RPM are verified before a user-controlled native install. Signed online in-place updates have been demonstrated by the maintainer. | No unattended install, platform-vendor signature, store approval, or guaranteed first-run/update behavior on every device. Use only official project assets; do not uninstall just to update. |

Jolla's [Application Permissions documentation][3] describes the Sailjail sandbox and explicit grants. The [Messaging architecture reference][4] explains how system messaging uses the telephony stack and communications-history services. Open-source APIs do not automatically give a normal app permission to call every service or write every database. On the tested Callback build, Grouper deliberately avoids changing the stock message database, system permissions, APNs, device identity and routing configuration. The temporary cellular-session mechanism is scoped to a diagnostic or explicit message submission, not a permanent network change.

The precise cause of every denied native API is not established. Do not infer that a particular Jolla or Commodore employee decided to prohibit a feature, or that every Sailfish OS device behaves identically. An approved system integration or vendor-provided permissions may enable closer integration in the future; that is an engineering possibility, not a promised feature.

Grouper requests CommunicationHistory, Internet, Pictures, MediaIndexing and Contacts. The current experimental distribution is a project RPM; it has not been certified for Sailfish Harbour or Commodore's store. See [privacy](PRIVACY.md).

## What the vendor has said about messaging

Commodore's [Callback FAQ][2] distinguishes direct picture MMS from group MMS. Its current group chat/RCS recommendation involves Beeper and a linked Android phone with an active SIM; native group MMS is described as forthcoming. Availability can depend on the network and third-party service.

Grouper takes a different approach: use the Callback's existing carrier MMS service directly, without a Grouper subscription, relay, companion Android phone, or additional phone line. Standard carrier messaging and data charges may still apply. Grouper neither implements nor promises the RCS or other messaging functions offered by Beeper. We welcome a supported native solution from the vendor; Grouper does not replace such a solution or imply its endorsement.

## Evidence and owner reports

We deliberately distinguish vendor statements, our own physical handset testing, outside owner reports and engineering hypotheses.

- **Maintainer handset observations:** On one Callback 8020 (Sailfish OS 5.3.0.27, T-Mobile US), the owner tested recovered group MMS/reply-all, group creation, carrier acceptance and receipt on other devices, photo MMS, and retry following a failed submission. An early send failed with Wi-Fi connected; after scoped cellular routing work, the owner observed successful sending with Wi-Fi left on. Names imported through People persisted. Signed LAN and GitHub-hosted update paths were installed successfully. The owner reported that r38's optional panel layout worked well; that is not independent validation of every feature, layout or carrier.
- **Community observations, not Grouper tests:** A [December 2026 owner discussion][5] includes reports of Callback use on Mint Mobile and on Three in the UK, and another owner reporting that restoring the ordinary MMS settings resolved a picture-text issue. These are individual, self-reported experiences, not proof of native group MMS or Grouper compatibility. Another [December 2026 firsthand Callback impressions post][6] reports T-Mobile service working, AT&T and Verizon unavailable, and no native group MMS in that experience. Neither report establishes the exact cause of a failure, the network-wide status, or Grouper support. They offer no guarantee for another SIM, plan, location, firmware or device.
- **Engineering evidence:** Current Grouper's direct MMS endpoint and HTTP path are fixed for the tested T-Mobile route. [Sailfish's MMS settings guide][7] explains that carrier-provided MMS access-point settings can differ. [AT&T's own APN guidance][8] specifies an MMS server and proxy for relevant devices. The [Android open-source APN catalog][9] shows different Verizon MMS endpoint and context configurations. These are evidence for researching carrier-specific routes, not permission to change APNs or a proven Callback configuration. We have not verified ordinary app access to the precise context on non-T-Mobile Callback devices.
- **What remains unverified:** Network and plan variants, roaming, large/new group permutations, delivery receipts, full stock integration, clean-install and every firmware/layout combination, and the next revision's physical behavior. Community reports will be added only with dated source links, precise scope and evidence labels. A report that only calls or SMS work will never be entered as a successful MMS test.

The maintainer reported r39 opens at the newest message and the jump-down action works. Reopening a conversation also returns to the newest message; preservation across reopen is not established. Revision 40 added an explicit carrier check and copy-only diagnostic report, not a verified additional carrier route. The maintainer reported a successful cellular test and group send with Wi-Fi on; one earlier attempt had an unknown outcome and one recipient experienced a delay of unestablished cause. Revision 41 added local coarse send diagnostics. Its first direct MMS attempt failed before submission, then manual retry was accepted; the exact cause was not established. A separate group text arrived on an iPhone, and neither accepted send appeared in Messages. Revision 42 added bounded pre-submission route recovery and more detailed history diagnostics. The maintainer reported direct acceptance after recovery, separate group acceptance, actual receipt by all intended recipients with Wi-Fi and mobile data enabled, and no duplicates. Both outgoing records remained absent from Messages. Direct normalized native roster evidence was positive, while the group result remained ambiguous. Revision 43 added distinct read-only blocker diagnostics without changing transport; the maintainer reported multiple matching native conversations. Revision 44 compares competing matching native conversations read-only without selecting or merging a candidate. It retains ambiguity as a blocker and current SIM remains unverified. Comparison is bounded at 16 candidates and 512 eligible MMS events. Revision 44 handset validation is pending.

## Safe first checks and reporting

1. Confirm ordinary network service with your existing carrier and verify the vendor's compatibility guidance. If the SIM, network registration, calls or ordinary SMS are unusable, address those with the carrier/vendor first.
2. Use stock Messages with an already established ordinary conversation to check whether a complete MMS is actually received. Keep stock Messages available; do not rely on experimental Grouper as the only way to receive important messages.
3. In Grouper, enable only its normal requested permissions if you choose. Read existing history, inspect the correct members, and use Help & diagnostics for the existing explicit no-message cellular test. Carrier check reports an allowlisted provider-label hint and root telephony-interface metadata only; it does not verify the active SIM, MMS APN or correct route. Copy report is optional and local; review the text before sharing. Do not change system settings merely to force a test to pass.
4. If you are using a Grouper-supported configuration and choose to test a real send, use consenting recipients. Their actual receipt is separate from carrier acceptance. Do not repeatedly resend a possibly submitted message. Do not send test messages to emergency or service short codes.
5. Report the Grouper revision, Callback OS version, carrier/plan category, whether basic service works, whether Wi-Fi and mobile data are on, and the exact non-sensitive result. Separate stock SMS, stock photo MMS, Grouper receipt, Grouper send, and actual recipient receipt. Never publish personal phone numbers, SIM/device identifiers, screenshots containing messages or contact data, credentials, raw private logs, or real photos.

Future compatibility development will preserve the working T-Mobile baseline, investigate approved SIM/context access, build narrowly validated carrier profiles, test no-message reachability, and validate on genuinely provisioned devices with consenting testers. Neither network approval nor an actual recipient outcome can be simulated into a claim of support.

[1]: https://commodore.net/callback/compatibility/
[2]: https://commodore.net/store/callback-8020
[3]: https://docs.sailfishos.org/Develop/Apps/Application_Permissions/
[4]: https://docs.sailfishos.org/Reference/Core_Areas_and_APIs/Apps_and_MW/Messaging/
[5]: https://www.reddit.com/r/dumbphones/comments/1you9zr/commodore_callback_is_my_dream_phone/
[6]: https://www.reddit.com/r/dumbphones/comments/1ynh4w4/commodore_callback_initial_impressions/
[7]: https://docs.sailfishos.org/Support/Help_Articles/Messages/Messages_App/
[8]: https://www.att.com/support/article-modal/wireless/KM1062162/
[9]: https://android.googlesource.com/device/sample/+/main/etc/apns-full-conf.xml
