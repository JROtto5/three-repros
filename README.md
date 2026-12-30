# three-repros

Minimal reproductions for three.js issues, runnable in the browser.

[![The #34697 repro on three.js r187: the render pass resumed after a framebuffer copy writes the beginning timestamp again (begin index 0, end index 1), highlighted in red](docs/34697-repro.png)](https://jrotto5.github.io/three-repros/34697/)

<sub>The #34697 repro running on three.js r187 in headless Chromium with software WebGPU. The pass resumed after a framebuffer copy reuses the first pass's query slots.</sub>

| Issue | Repro | What it shows | Status |
|---|---|---|---|
| [#34697](https://github.com/mrdoob/three.js/issues/34697) | [34697/](https://jrotto5.github.io/three-repros/34697/) | WebGPU timestamp queries of split (`?`), nested (`?reflector`), shadowed (`?shadow`) and layered (`?layered`) render passes. Results are printed on the page. Needs a browser with WebGPU and `timestamp-query`. | Fixed upstream by [#35414](https://github.com/mrdoob/three.js/pull/35414) (r188). The repro pins r187, so it still shows the bug. |

MIT licensed. Index of all repros: https://jrotto5.github.io/three-repros/
