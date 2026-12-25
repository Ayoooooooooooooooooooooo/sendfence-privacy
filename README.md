# SendFence – Privacy Policy

**Effective date:** 25 December 2026

SendFence is a browser extension that warns you before you send an email whose
recipients belong to two or more outside organisations (email domains). It works
in Gmail and Outlook on the web. SendFence is not affiliated with, endorsed by,
or sponsored by Google or Microsoft.

**In short: SendFence handles email addresses inside your browser to do its
check, and only after you agree. It never sends them to the developer or to
anyone else. It makes no network requests and contains no analytics or
tracking.**

## Your agreement

When you install SendFence, a page opens that lists what it reads and why.
Until you press **I agree**, SendFence reads nothing on your mail pages and
checks nothing. You can withdraw your agreement on the same page at any time,
which turns SendFence off and deletes the account domain it kept.

## What SendFence collects and uses

"Collects" here means read and used on your own device. Nothing leaves it
except the settings your browser may sync, described below.

- **Recipient email addresses:** the To, Cc and Bcc fields of the message you
  are sending, when you press **Send** or a send keyboard shortcut. Used only to
  work out which outside domains the message is going to and to show you the
  warning. Dropped after the check, never stored.
- **Your own account's email address:** read when the mail page loads and when
  you send, so that your own organisation is not counted as "outside". Only the
  domain part (for example `yourcompany.com`) is kept, on this device
  (`chrome.storage.local`).
- **Your settings:** on/off, warn or block mode, your own domains, and pairs of
  domains you allow together. Kept with `chrome.storage.sync`, which your browser
  may copy to your other devices through your own browser account.
- **The date you agreed**, kept on this device.

In Outlook, when a recipient is shown only by name (a saved contact), a small
part of the extension running in the page reads that contact's address from the
information Outlook already holds in the page, so the check can include it.

SendFence does **not** read the subject, the body or the attachments of your
emails, and does not read any other emails.

## Sharing

SendFence shares your data with no one. The developer never receives it, and no
person can read it. It is not sold, not used for advertising, and not used to
determine creditworthiness or for lending purposes.

## Limited Use

SendFence's use of user data complies with the Chrome Web Store User Data
Policy, including the Limited Use requirements. Data is used only to provide the
single purpose described above.

## Permissions

- **storage** - to save the items listed above.
- **Access to mail.google.com and Outlook on the web** (outlook.office.com,
  outlook.office365.com, outlook.live.com, outlook.cloud.microsoft) - to check the
  recipients of a message when you send it. It runs only on these sites.

## Deleting your data

Withdraw your agreement or change your settings in the extension at any time.
Removing the extension deletes what it stored on this device.

## Children

SendFence is a general productivity tool and is not directed at children.

## Changes to this policy

Updates are published at this same address with a new effective date. If
SendFence ever handles data differently, the extension itself will tell you.

## Contact

Open an issue in this repository (the **Issues** tab).
