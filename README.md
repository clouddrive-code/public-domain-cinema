# 拾光影殿 · Public Domain Cinema

[简体中文](README.zh-CN.md)

🌐 **Live demo:** https://videos.loc.cc/
An ever-open public-domain cinema: watch Nosferatu, Metropolis, The General and other public-domain classics, auto-synced from Internet Archive. Single file, zero backend.

> 📸 Screenshot placeholder — add homepage screenshots under `docs/screenshots/` after deploying.

## Features

- Daily auto-curated screening + a public-domain library that grows every day
- On-this-day in film history, a century-of-cinema gallery, trivia projector
- Public-domain year calculator for copyright expiry
- Keyboard shortcuts; single index.html, zero build, zero backend

## One-click deploy

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/clouddrive-code/public-domain-cinema)

Cloudflare copies this repo to your GitHub account and deploys it as a static site (`wrangler.jsonc` configures Workers static assets). Add your custom domain afterwards in the Cloudflare dashboard.

## Manual deploy (Cloudflare Pages)

1. Fork / download this repo;
2. Cloudflare dashboard → Workers & Pages → Create Pages project → connect the Git repo (or direct upload);
3. No build command; output directory `/` (root contains `index.html`);
4. Deploy, then optionally bind a custom domain.

Local preview: `npx wrangler dev` or open `index.html` with any static server.

## Data & acknowledgements

Content: [Internet Archive](https://archive.org) public-domain film collection. Copyright status may vary by jurisdiction — verify before commercial use.

Thanks to Cloudflare Pages / Workers for static hosting.

## Contact & sponsorship

- **Developer contact**：[alexkunde2001@outlook.com](mailto:alexkunde2001@outlook.com)

| Network | Address |
| --- | --- |
| Ethereum | `0xab6a74B217D0F1A35c46dcfa5298cE0edB8676dD` |
| Polygon | `0xab6a74B217D0F1A35c46dcfa5298cE0edB8676dD` |
| Bitcoin | `bc1qhn4m5674pkrapty3m9euycf63vvrc25828wdk0` |
| Solana | `37zrfoYkB6RLjmKHdvgHhZmRQs62NCiTq6gnHdPhCGy6` |
| Tron | `TUgimJHWz7bpVF9J8wha7n6QtQD3TsioY1` |

## License

MIT, see [LICENSE](LICENSE). Third-party content rights are noted above.
