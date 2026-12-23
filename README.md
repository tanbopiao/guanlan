<h2 align="center">
    <br>
    观澜 Guanlan — flv.js (community revival)
    <br>
    HTML5 FLV Player in pure JavaScript, powered by MSE
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-guanlan">Why Guanlan</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---

**Why Guanlan (观澜)?** "观水有术，必观其澜" — to master water, watch its waves. A streaming player reads the flow of media packets and renders the current. Watching a live stream is watching the waves. The name honors the tool's essence.

This is a **community revival** of [flv.js](https://github.com/bilibili/flv.js) — Bilibili's pure-JavaScript FLV player built on Media Source Extensions, powering HTML5 live and on-demand FLV playback without Flash.

The upstream project has been effectively dormant: the last commit to `main` was September 2021 (same day as the last release v1.6.2), and **24 pull requests** sat unreviewed while 426 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `4234308` (2021-09-13), preserving full history and the original Apache-2.0 license.
- **Triage**: all 24 open pull requests were reviewed and triaged; playback-correctness fixes land first (codec-change freeze in live-mixing scenarios, A/V sync, big-endian parsing), then the 10 dependency-bump PRs are batched.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
npm install guanlan  # or: flv.js revival build
```

```html
<video id="player" controls></video>
<script src="guanlan.min.js"></script>
<script>
    guanlan.createPlayer({
        type: 'flv',
        url: 'https://example.com/live/stream.flv'
    }).attachMediaElement(document.getElementById('player'));
</script>
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order.

## Acknowledgments

flv.js was created by [Bilibili](https://github.com/bilibili) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [Apache License 2.0](LICENSE). Upstream copyright and license are preserved in full.


## FAQ

**What is guanlan?**
Guanlan (guanlan) is a community revival of [flv.js](github.com/bilibili/flv.js) maintained by the tanbopiao preservation network, kept aligned with the network's curation standard and actively maintained.

**How does this relate to the upstream project?**
All credit for the original project belongs to the upstream authors. This repository preserves their work with attribution and license intact, and adds ongoing maintenance on top; it is not affiliated with or endorsed by the upstream project.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**What license does it use?**
The upstream Apache-2.0 license is preserved as-is.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->

## Agent 一键接入

```bash
npm install guanlan  # or: flv.js revival build
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
