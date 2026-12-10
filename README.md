# Chain Firsts Index

Chain Firsts Index is a static browser tool that turns `key=value` lines (cluster, version, minBytes, window, includeFailed) into a SHA-256 hashed JSON envelope with a `query` object and a constant `rpc` block that sets `maxSupportedTransactionVersion` to 1, and sizes it against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/chain-firsts-index/. Everything runs in your browser: no server, no account, no analytics, no key custody.

It is not an index. There is no RPC or network call, no chain data, no list of firsts and no validation of claims. `query` holds your lines as strings, and the page only hashes and measures them.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   cluster=mainnet-beta
   version=1
   minBytes=1233
   window=60m
   includeFailed=false
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`trend`), a `createdAt` timestamp, `contentHash` (`sha256:` plus the SHA-256 of your trimmed input text, via Web Crypto), plus your lines as a `query` object (every value is a string: `includeFailed=false` stays the text "false"), and `rpc: { maxSupportedTransactionVersion: 1 }`, a constant block that does not depend on your input.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `chain-firsts-index-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not query a chain, index or validate anything, call an RPC, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/chain-firsts-index
cd chain-firsts-index
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Chain Firsts Index?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that copies `key=value` query parameters into a hashed JSON envelope and shows how the envelope sizes against Solana transaction v1.

### Does it find or validate the first transaction of a kind?

No. The default `minBytes=1233` reads like a search for transactions above the 1,232-byte legacy limit, but nothing queries a node or an indexer. The output only describes a query that some other program would have to run.

### What is the fixed `rpc` block for?

It records `maxSupportedTransactionVersion: 1`, the setting an RPC reader needs to see version 1 transactions, next to your query. The tool makes no RPC calls, so the block is informational and is the same for every input.

### Is the output deterministic?

Only partly. The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `query` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/chain-firsts-index&type=Date)](https://www.star-history.com/#nirholas/chain-firsts-index&Date)

<!-- three.ws:growth -->
## Support the project

If chain-firsts-index saves you time, **[star it on GitHub](https://github.com/nirholas/chain-firsts-index)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=chain-firsts-index%3A%20Write%20a%20chain%20query%20as%20key%3Dvalue%20lines%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fchain-firsts-index) · [Share on Bluesky](https://bsky.app/intent/compose?text=chain-firsts-index%3A%20Write%20a%20chain%20query%20as%20key%3Dvalue%20lines%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fchain-firsts-index) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fchain-firsts-index) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fchain-firsts-index&t=chain-firsts-index%3A%20Write%20a%20chain%20query%20as%20key%3Dvalue%20lines%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fchain-firsts-index&title=chain-firsts-index%3A%20Write%20a%20chain%20query%20as%20key%3Dvalue%20lines%20in%20a%20hashed%20JSON%20envelope%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/chain-firsts-index` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/chain-firsts-index/issues) or [start a discussion](https://github.com/nirholas/chain-firsts-index/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/chain-firsts-index)](https://github.com/nirholas/chain-firsts-index/graphs/contributors)

<!-- /three.ws:growth -->
