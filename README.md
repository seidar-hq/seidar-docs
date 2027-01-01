# Seidar Docs

Public documentation site for [Seidar](https://seidar.xyz) — non-custodial Stellar DeFi workspace — published at [docs.seidar.xyz](https://docs.seidar.xyz).

Built with [Docusaurus 3](https://docusaurus.io/).

## Local Development

```bash
npm ci
npm start
```

## Build & Validation

Broken links and anchors fail the build (`onBrokenLinks: 'throw'`, `onBrokenAnchors: 'throw'`):

```bash
npm run typecheck
npm run build
```

## Contributing

Documentation improvements, protocol integration guides, security explainers, and typo fixes are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[MIT](./LICENSE)
