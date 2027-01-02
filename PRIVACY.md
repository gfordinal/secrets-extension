# Privacy policy of Secrets

Last changed: 2027-01-02

Secrets is a browser extension for passwords. It is a modified version of the open source Bitwarden® browser extension, created by Bitwarden, Inc., under the same license (GPL-3.0), and is not affiliated with or endorsed by Bitwarden, Inc. This policy covers the extension, not the server your account is on: that has its own. It is offered by gfordinal.

Questions: [Issues](https://github.com/gfordinal/secrets-extension/issues) of the project. Everybody can read them, so never write passwords or anything from your vault there.

## In short

- The author runs no server for this extension and receives no data from it.
- Your vault is encrypted on your device and sent only to the server you chose.
- No analytics, no advertising, no tracking, no sale of data.

## What the extension handles

| Data | What for | Where it stays |
|---|---|---|
| Your account: email address, server address, sign-in tokens | to sign in and sync | on your device and on your server |
| Your master password | to unlock the vault | in memory only, while it is used; the server receives a hash derived from it, never the password |
| Your vault: logins, passwords, passkeys, one-time code keys, notes, cards, identities, bank details, attachments | to show, fill and save them | encrypted on your device and on your server |
| Forms on the pages you open (field names, and what you typed when you submit a login, address, card or IBAN form) | to fill fields, to offer to save, and to notice whether the site accepted a saved password | in memory on your device, until you save it or dismiss it, at most 10 minutes for addresses, cards and IBANs and for noticing an accepted password, and it is cleared when the vault locks. The card's security code is never offered for saving by this prompt |
| When a saved password last signed you in (the internal number of the login and a time, no address, name or password) | to show the login that works first, and to offer to archive the older ones | on your device only, also after you log out. Nothing is noted before you clicked "OK" in the note about it or "Agree and continue" on the first page, or switched it on in the settings. Switching off "Remember which passwords worked" deletes the times of that account. Private windows are left out |
| The last run of "Sort out a vault" (the internal numbers of the items, of their copies, and of the organization and collection, and a time; no name, address or password) | to undo it, or to go on after it broke off | on your device only, at most 30 days. It is noted only after you clicked "Move" or "Archive" in the question before a run, and removed when you undo the run or log out |
| Addresses of the pages you open | to find the logins that belong to the page | compared on your device; an address becomes part of a login only when you save it |
| Names and passwords for sites that ask with the browser's own sign-in window | to answer it, only for logins where you switched this on | from your vault to that site |
| Clipboard | to copy what you choose and to clear it later, if you set a time. To clear it safely the extension checks whether the clipboard still holds the copied value | on your device |
| Settings, last used dates, a time stamp of the last page of the popup, the height of the sign-in pages | to work as you set it | on your device; a few settings are part of your account |

If you set "Session timeout" to "Never", the key that opens your vault is stored on your device, so anyone with access to your device's files could open the vault.

## Who the extension talks to

**Always or while you are signed in**

| Address | What it receives |
|---|---|
| Your server (self-hosted, or the Bitwarden cloud if your account is there) | sign-in data, your encrypted vault, the extension's version, browser type and a random device number |
| The Bitwarden cloud (`api.bitwarden.com`), before you choose your server | one request for its public configuration, with the extension's version and browser type. No account data |
| Icon service of your server (`icons.bitwarden.net` with a Bitwarden cloud account) | the host names of your saved logins, such as `example.com`, to show website icons. To find the page for changing the password of a login: the website addresses saved in it. You can switch both off: Settings, Appearance |
| Your browser's push service (Google in Chrome), only if your server uses it | a registration address, so your server can say that something changed |

**Only when you use the feature**

| Feature | Address | What it receives |
|---|---|---|
| Create account | The Bitwarden cloud, or the server you set | your email address, your name if you enter it, and with the Bitwarden cloud your choice about emails from Bitwarden, Inc. The account belongs to that service, under its terms and privacy policy. If the last step happens in the extension: keys and a hash made from your master password, never the password |
| Check a password for known leaks | `api.pwnedpasswords.com` | the first five characters of the SHA-1 hash of the password. Neither the password nor its full hash |
| Email aliases in the generator | the service you set up: SimpleLogin, addy.io, Firefox Relay, Forward Email, DuckDuckGo or Fastmail | your key for that service and, with some, the name of the website |
| Import from LastPass, Keeper or 1Password | that service, and the sign-in service it uses | your sign-in there |
| Passkeys | the website that asks for it | the passkey answer. For passkeys shared by several sites, the site's public file `/.well-known/webauthn` is read |
| Attachments | your server or the storage it names | the encrypted file |
| Fill rules, off by default | `fillassist.bitwarden.com` or the address your server names | a request for a public list. Nothing about you |
| Warning of phishing sites, only if your server offers it | `assets.bitwarden.com`, `raw.githubusercontent.com` | a request for a public list. The comparison happens on your device |
| Event log, only for organisations that use it | your server | which item was viewed, filled or copied, and when |

These services have their own privacy policies. As with any request, they see your network address.

## Sharing

The author receives nothing and therefore shares nothing. Data goes only to the addresses above, only for the purpose named there. It is not sold, not used for advertising, not used to judge creditworthiness, and no person reads it.

## Limited use

The use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## Security

Vault contents are encrypted on your device before they are sent or stored. The extension sends account data only over HTTPS.

## Deleting your data

"Log out" removes the vault from this device. The times at which saved passwords signed you in stay, so that they are there when you log in again; switching off "Remember which passwords worked" in the settings deletes those of your account. Removing the extension removes everything it stored in the browser. What is on your server is deleted there: ask whoever runs it.

## Changes

A change in how data is handled is announced in the extension before it takes effect, and the date above changes.

## Trademark

Bitwarden is a trademark or registered trademark of Bitwarden, Inc. in the United States and/or other countries.
