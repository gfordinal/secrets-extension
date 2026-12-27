# Secrets

A browser extension for passwords with a small, quiet look: your logins for the open page in one short list, a dropdown in login fields only when there is something to fill, one-time codes, passkeys, cards, identities and bank details. In a wide browser tab, the vault shows the list and the open item side by side.

**Secrets is a modified version of the open source Bitwarden® browser extension, created by [Bitwarden, Inc.](https://github.com/bitwarden/clients)** It is a private project, not affiliated with, supported or endorsed by Bitwarden, Inc. It works with a Bitwarden account or an account on a compatible server, and offers no accounts of its own.

## What it looks like

The vault in a browser tab, with an open item beside the list:

![The vault in a browser tab, light: a menu at the left, a list of twelve logins with website icons, and at the right the open GitHub login with user name, hidden password, one-time code and note](pictures/vault-light.png)

![The same vault page in dark mode](pictures/vault-dark.png)

The toolbar icon opens the logins of the page you are on:

| Light | Dark |
|---|---|
| ![Small window "Saved passwords for this site", light: two logins for github.com, the first with a one-time code](pictures/popup-light.png) | ![The same list of saved logins in dark mode](pictures/popup-dark.png) |

The details of a login, here with a one-time code:

| Light | Dark |
|---|---|
| ![Details of one login, light: user name, hidden password, one-time code with a countdown ring, note, and the buttons View, Edit and Fill](pictures/details-light.png) | ![The same details in dark mode](pictures/details-dark.png) |

The dropdown in a login field:

| Light | Dark |
|---|---|
| ![A made-up sign-in form, light: below the email field a dropdown offers two saved logins](pictures/dropdown-light.png) | ![The same form and dropdown in dark mode](pictures/dropdown-dark.png) |

The question after signing in with a new login:

| Light | Dark |
|---|---|
| ![Small window "Save login", light: website, user name and the button Save](pictures/save-light.png) | ![The same "Save login" window in dark mode](pictures/save-dark.png) |

All accounts in these pictures are made up; the names and icons of the websites belong to their owners, are only examples, and there is no connection between them and this project.

## Source code of each version

The source code is not in the file list above but under [Releases](https://github.com/gfordinal/secrets-extension/releases), one release for each version in the store.

1. Look up the version number: in the extension under Settings › About › "About Secrets".
2. Open the release with that number.
3. Take the file `secrets-<version>-source.zip`. GitHub adds two links called "Source code" to every release by itself; they hold only the files of this page (texts and pictures), not the source code of the extension.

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
