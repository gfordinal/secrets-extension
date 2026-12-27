# Secrets

A browser extension for passwords with a small, quiet look: your logins for the open page in one short list, a dropdown in login fields only when there is something to fill, one-time codes, passkeys, cards, identities and bank details. In a wide browser tab, the vault shows the list and the open item side by side.

**Secrets is a modified version of the open source Bitwarden® browser extension, created by [Bitwarden, Inc.](https://github.com/bitwarden/clients)** It is a private project, not affiliated with, supported or endorsed by Bitwarden, Inc. It works with a Bitwarden account or an account on a compatible server, and offers no accounts of its own.

## Source code of each version

The source code is not in the file list above but under [Releases](https://github.com/gfordinal/secrets-extension/releases), one release for each version in the store.

1. Look up the version number: in the extension under Settings › About › "About Secrets".
2. Open the release with that number.
3. Take the file `secrets-<version>-source.zip`. GitHub adds two links called "Source code" to every release by itself; they hold only the three files of this page.

The archive holds the complete source code of that version, a list of all files changed or added, and the packing step.

## Build it yourself

You need Node 24 with npm 11 and git. In the unpacked archive:

```bash
cd clients
npm ci
cd apps/browser
npm run build:prod:chrome
```

Then open `chrome://extensions`, switch on "Developer mode", choose "Load unpacked" and take the folder `clients/apps/browser/build`. The `README.md` in the archive says how the package in the store is made from it.

## Privacy

The author runs no server for this extension and receives no data from it: [privacy policy](PRIVACY.md).

## Questions and problems

Use [Issues](https://github.com/gfordinal/secrets-extension/issues). Everybody can read them: **never write passwords, one-time codes, recovery codes or anything from your vault there**, and black them out in pictures. Please do not ask Bitwarden, Inc. for help with this version. For your account or your server, ask whoever runs it.

## License

[GNU General Public License, version 3](LICENSE), the same as the original. No warranty. You may use, change and pass on the program under its terms.

Bitwarden is a trademark or registered trademark of Bitwarden, Inc. in the United States and/or other countries. The license gives no right to use it.
