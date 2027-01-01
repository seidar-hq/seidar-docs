# Contributing to Seidar Docs

Thank you for helping improve Seidar's documentation!

## Getting Started

```bash
npm ci
npm start
```

## Guidelines

1. Keep explanations clear, concise, and accurate to live Stellar mainnet behavior.
2. Never add placeholder screenshots or unverified contract addresses.
3. Run both checks locally before opening a pull request:
   ```bash
   npm run typecheck
   npm run build
   ```
4. Link related issues in your PR description (`Closes #<issue>`).
5. All PRs require passing CI checks and maintainer (`CODEOWNERS`) approval.
