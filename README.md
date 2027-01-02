# Grouper

A native group messaging companion for the Commodore Callback 8020, built for Sailfish OS.

Grouper is an independent, experimental community project addressing the phone's group MMS limitations. It uses the existing SIM, carrier MMS service and phone history. There is no Grouper relay, account, subscription or advertising service. Normal carrier messaging and data charges may apply.

**Current test release: 0.2.13, revision 44 (ARM64).** Earlier revisions including r42 and r43 were tested on a Callback 8020 using T-Mobile in the United States; revision 44 still requires handset testing. This is early software, not an official Commodore or Jolla product or a replacement for the system Messages application. Do not rely on it as your only means of receiving important messages.

## Compatibility: read before downloading

**Grouper cannot activate a SIM, transfer a number, unlock a carrier-rejected phone, enable VoLTE or fix missing cellular service.** It needs an already working, properly provisioned Callback and eligible incoming MMS history. Working calls or SMS alone do not prove MMS works.

As of January 1, 2027, [Commodore's compatibility page](https://commodore.net/callback/compatibility/) lists Commodore Mobile and T-Mobile-based networks; AT&T and Verizon network approval is still pending. Grouper has been physically tested on **T-Mobile US** only. Commodore Mobile, individual MVNOs, AT&T, Verizon and international carriers have not been verified for Grouper's direct MMS transport. This is not a blanket promise or denial of basic phone service on a particular plan.

Read the [compatibility and known limitations guide](COMPATIBILITY.md) for the carrier matrix, what the vendor has stated, what we've actually tested on the handset, community observations, permission constraints, and why SMS handoff and incomplete history mirroring remain. It also explains what Grouper cannot do and how to report useful, redacted testing results.

## What it does

- Displays recently available native SMS and MMS conversations, including groups, in one inbox.
- Sends direct and group MMS using the carrier's mobile data route, supports photos, and can explicitly retry a definitely unsubmitted text.
- Offers conversation titles, pins, drafts, search, local unread state, message previews and adjustable appearance. Style includes independently adjustable conversation reading size, spacing, clearer message details, stronger keypad focus and a choice of Plain, Dividers or Panels. Help & diagnostics explains common limitations, offers explicit no-message network checks and a carrier compatibility check with an optional redacted copy-only report, and a read-only History check for the latest new MMS attempt.
- Provides a contact-name import through the native People sharing workflow where direct contact access is unavailable.
- Lets you check for signed updates online, with a signed local-network recovery option.

## Before installing

- This RPM targets the ARM64 Callback 8020 running Sailfish OS. Other phones, OS versions and carriers are not supported or verified. Grouper's direct MMS transport is specific to T-Mobile US.
- Obtain the revision's ARM64 RPM from the official project release page on a computer and transfer the file using a method supported by your phone. Use the platform's normal, user-controlled RPM installer. If the platform refuses to install it, stop; do not root the phone or bypass its security protections.
- Install updates over the existing package rather than uninstalling first. Package name: `callback-group-inbox-20d`. Uninstalling or resetting app data may lose Grouper-local messages, settings and drafts.
- On first launch, enter this phone's own US/Canada number, then Save number. Receive a complete native group MMS before trying to create a new group, since the app uses recent incoming subscription evidence. The new-group page requires 2–8 distinct supported numbers.
- Direct SMS uses **SMS in Messages**, which opens a draft in the system Messages app. Complete sending there. Grouper does not send SMS itself.
- Grouper's outgoing MMS attempts are stored locally; they do not necessarily appear in stock Messages. Stock incoming/outgoing history is only shown where readable and unambiguous. Revision 40 labels qualifying system-recorded outgoing SMS/MMS separately; revision 41 records private attempt identity and checks native-history feasibility. No Grouper-to-stock writeback is implemented. Carrier acceptance is not proof that every recipient received the message.

## Getting updates

In Grouper open **Style > About & updates**, choose **Source: Online**, and choose **Check online**. A newer compatible signed release can be downloaded and handed to the native installer, which you must confirm. No unattended installation. An equal or older signed revision will not install. The current updater does not support automatic signing-key rotation, and a future incompatible release series may require a manual upgrade.

The maintainer reported successful signed local upgrades through revision 35 and successful signed online upgrades to revisions 36 and 37 on a real Callback 8020. Revision 38 adds optional message layouts, setup guidance and diagnostics. The maintainer reported that r38 worked properly on the handset and preferred Panels; other variations and first-run setup still require further handset testing. The maintainer reported r39 opens at the newest message and its jump-down action works; returning to a conversation also opens at the newest message, rather than preserving an earlier scroll position. Revision 40 added a local diagnostic and clearer history-source labels. The maintainer verified native outgoing SMS and Gallery-shared picture MMS appeared in Grouper; Grouper-generated MMS remained absent from stock Messages. Revision 41 added private attempt tracking and an explicit read-only history check. In r41 the maintainer observed a transient pre-submission failure followed by accepted retry. Revision 42 added one bounded pre-write connection recovery and expanded read-only conversation matching. The maintainer reported direct and existing-group text MMS delivery with both radios enabled and no duplicates, including direct recovery. The direct native roster matched after normalization; the group result remained ambiguous. Revision 43 separated native history blockers; the maintainer reported multiple matching native conversations. Revision 44 reports bounded aggregate comparisons of competing native conversations and accessible diagnostic detail lines without selecting an entry or sending another message. The existing T-Mobile route is retained; no automatic payload resend, alternate carrier route or stock writeback. Revision 44 still requires handset testing.

If you are still on revision 34, its GitHub redirect bug requires a signed LAN update or a verified project RPM installed normally as a one-time bridge. Revision 35 can check the corrected online route. After a confirmed installation, a running older executable must be reopened to activate the new code. Revision 36 refreshes the package-file revision on returning to the app and opening About & updates, and distinguishes that marker from the running revision; it does not claim that an installer handoff completed the transaction.

Download only from [Grouper Releases](https://github.com/bigweld-jpg/grouper-releases/releases). Do not share or install repackaged binaries from unofficial sources. Every release includes the exact RPM for that revision, its signed update manifest, and a corresponding source archive. The package is not signed by Commodore or Jolla; the Grouper manifest signature is a separate project authenticity check.

## Data and reporting

The app uses the phone's existing history where the OS permits read-only access, and maintains its own local data. See [PRIVACY.md](PRIVACY.md) in the source archive or the included release documentation for details. Do not post message text, screenshots containing names/numbers, phone identifiers, real attachments, private keys, or carrier account information in public issues. Report revision, OS, carrier, coarse network condition and the exact non-sensitive error label.

## Source and credits

This project is developed with substantial AI-assisted coding and review, directed and tested on physical hardware by its human maintainer. Automated tests and human testing complement each other; neither makes the project production-ready.

Project source is distributed under GNU GPL v2 only (GPL-2.0-only). Vendored components retain their original license notices. See the corresponding source archive for the license, source, build instructions, tests, and third-party notices. Platform dependencies are supplied separately by the Sailfish OS/SDK providers. Commodore, Callback, Jolla, Sailfish OS and T-Mobile are used descriptively; no affiliation or endorsement is claimed.
