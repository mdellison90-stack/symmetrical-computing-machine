# Asymmetric Key Generator

A desktop application for generating asymmetric key pairs and deriving a public
key from a private key.

The app can generate Ed25519 keys or RSA keys with 2048- or 4096-bit moduli.
Private keys are encoded as PKCS#8 PEM and public keys as SPKI PEM. You can
also paste a PKCS#8 private key to display its public key, then copy or save
either key.

## Development

Install dependencies and start the Electron app:

```sh
npm install
npm start
```

Run the JavaScript linter:

```sh
npm run lint
```

## Packaging

Build an unpacked application for the current platform:

```sh
npm run pack
```

Build the configured release targets:

```sh
npm run dist
```

The release targets are a universal macOS DMG, a Windows NSIS installer, and a
Linux AppImage. Build artifacts are written to `dist/`. macOS notarization is
skipped unless `NOTARIZE_APPLE_ID` and `NOTARIZE_APPLE_PASSWORD` are set; an
optional `NOTARIZE_APPLE_TEAM_ID` is also passed to the notarization tool.
Windows signing uses `WIN_CERTIFICATE_SUBJECT_NAME` when that environment
variable is set.

There is currently no test script in `package.json`.
