# Raymond de Oliveira

AI product leader in San Francisco (VP Product at [Green](https://green.com); previously Klarity/Within, Limit, NEXT Insurance, and Bain). Outside my day job, I build algorithmic trading systems and tiny, zero-dependency CLI utilities and MCP servers for hardware, firmware, RF, drone forensics, LAN lighting, 3D displays, and AI agents.

**[Website](https://www.raymonddeoliveira.com)** · **[Software Hub & Browser Workbench](https://www.raymonddeoliveira.com/software#workbench)** · **[Spatial 3D Bundle ($49)](https://www.raymonddeoliveira.com/software#bundle)** · **[Glama MCPs](https://glama.ai/mcp/servers?query=author%3Araydeoliveira)** · **[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?version=latest&search=raydeoliveira)** · **[Substack](https://raymonddeoliveira.substack.com/)** · **[X (@rayofolives)](https://x.com/rayofolives)**

---

## Zero-Install Cloud MCP Oracles (Try in 5 Seconds)

Five live Streamable HTTP MCP servers on Cloudflare Workers (`2025-03-26`) with unlimited free tiers and zero signup. Pay-per-call USDC (`x402`) or Polar Pro keys unlock synthesis, hardware SWAP routing, and compliance checks.

| Oracle | Free Tools (No Auth Required) | Metered / Pro | Try Live | Glama & Links |
|---|---|---|---|---|
| **[Qasmguard](https://github.com/raydeoliveira/qasmguard)** | `q_lint_qasm`, `q_profile_circuit`, `q_simulate`, `q_pauli_group` | `$0.005–$0.02` / [$29 Pro](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj) | [Browser Demo](https://www.raymonddeoliveira.com/software#qasmguard-example) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/qasmguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/qasmguard) · [Apify](https://apify.com/raydeoliveira/qasmguard-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/qasmguard) |
| **[Qecguard](https://github.com/raydeoliveira/qecguard)** | `qec_lint_dem`, `qec_inspect_dem`, `qec_synth_dem`, `qec_sample_syndromes` | `$0.005–$0.015` / [$29 Pro](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9) | [Browser Demo](https://www.raymonddeoliveira.com/software#qecguard-example) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/qecguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/qecguard) · [Apify](https://apify.com/raydeoliveira/qecguard-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/qecguard) |
| **[RFBench](https://github.com/raydeoliveira/rfbench)** | `rf_smith_transform`, `rf_link_budget`, `rf_txline`, `rf_touchstone_analyze` | `$0.01–$0.02` / [$29 Pro](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA) | [Browser Demo](https://www.raymonddeoliveira.com/software#rfbench-example) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/rfbench/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/rfbench) · [Apify](https://apify.com/raydeoliveira/rfbench-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/rfbench) |
| **[FlightMortem](https://github.com/raydeoliveira/flightmortem)** | `fm_inspect_log`, `fm_power_health`, `fm_fft_spectrum`, `fm_crash_diagnose` | `$0.01–$0.015` / [$29 Pro](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO) | [Browser Demo](https://www.raymonddeoliveira.com/software#flightmortem-example) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/flightmortem/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/flightmortem) · [Apify](https://apify.com/raydeoliveira/flightmortem-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/flightmortem) |
| **[Spatial MCP Oracle](https://github.com/raydeoliveira/spatial-mcp-worker)** | `spatial_link_budget`, `spatial_list_quirks` | `$0.005–$0.01` x402 / Bundle | [Workbench](https://www.raymonddeoliveira.com/software#workbench) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/spatial-mcp-worker) · [Hub](https://www.raymonddeoliveira.com/software#spatial-mcp-worker) |

```bash
claude mcp add --transport http qasmguard https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http qecguard https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http rfbench https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http flightmortem https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http spatial-mcp-worker https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp
```

---

## Local Hardware, Firmware & Bench CLIs + MCP Servers (11 Tools)

Eleven clean-room C17, Swift, and Python utilities (`142 KB` to `1.9 MB`, no runtime packages on macOS, `--json` + `--describe` + stdio MCP, and 15-second rollback safety on hardware writes).

**Install via Homebrew (`macOS` Apple Silicon; `Linux x86_64` for all 9 compiled CLIs `depthpipe`/`edidsmith`/`ergctl`/`glassweave`/`luxdmx`/`pdprobe`/`stereoweave`/`uvcpipe`/`xrctl`; `macOS` and `Linux` on arm64 and x86_64 for `gcodeguard`; `Python 3.12+` for `dutybench`). Homebrew 7 needs the full `raydeoliveira/tap/<name>`: after a bare `brew tap`, a short name is refused as coming from an untrusted tap.**

```bash
brew install raydeoliveira/tap/{dutybench,edidsmith,xrctl,depthpipe,glassweave,stereoweave,luxdmx,ergctl,pdprobe,uvcpipe,gcodeguard}
```

**Spatial 3D Wedge Complete Bundle:** [**All 4 Spatial CLIs for $49 one-time (save $57 vs. $106 separately)**](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74) (includes 4 perpetual keys for 3 devices each + unlocked `spatial-mcp-worker` calls).

| Utility | Size / Runtime | What It Does | Free Core / Pro | Links |
|---|---|---|---|---|
| **[DutyBench](https://github.com/raydeoliveira/dutybench)** | `Python 3.11+` | Firmware current-draw regression verifier for Joulescope CSVs & matched operating phases | Free Eval | [Release](https://github.com/raydeoliveira/dutybench/releases/tag/v0.1.0) · [MCP Reg](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fdutybench-firmware-power/versions/latest) |
| **[EdidSmith](https://github.com/raydeoliveira/edidsmith)** | `1.1 MB` | VESA EDID 1.4 / CTA-861 / DisplayID 2.1 parser, CVT-RB2 link-budget solver & safe rollback overrides (`macOS`/`Linux`) | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_pIMhrQJ83UQ82DxtgU7wU4yRWDOm9KHFbH32k35gjKV) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/edidsmith/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/edidsmith) · [Hub](https://www.raymonddeoliveira.com/software#edidsmith) |
| **[xrctl](https://github.com/raydeoliveira/xrctl)** | `142 KB` | 4-vendor C17 AR glasses CLI & MCP (XREAL, VITURE, Rokid, RayNeo): 2D/3D SBS rollback, tint, 120 Hz, 1000 Hz IMU (`macOS`/`Linux`) | Free Core / [$19 Pro](https://buy.polar.sh/polar_cl_xBuVDUMFZ51noqtr3hX44WD57cnL7LkElA3lL2Hy2Dc) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/xrctl/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/xrctl) · [Hub](https://www.raymonddeoliveira.com/software#xrctl) |
| **[DepthPipe](https://github.com/raydeoliveira/depthpipe)** | `937 KB` | 2D-to-3D Metal DIBR, CoreML Depth Anything V2 & MV-HEVC Spatial Video on Apple Silicon macOS; `probe`, `profile`, ISO BMFF `inspect`, `mcp` & Vulkan layer scaffold on Linux `x86_64` | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_pM3CJwYQ9ilUfvBxDVLf0iMGnTBJltLssCFFj1YSozm) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/depthpipe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/depthpipe) · [Hub](https://www.raymonddeoliveira.com/software#depthpipe) |
| **[GlassWeave](https://github.com/raydeoliveira/glassweave)** | `936 KB` | Cross-OS eye-tracked glasses-free 3D display CLI & MCP (Samsung Odyssey 3D, SpatialLabs, ASUS, Lenovo; `macOS`/`Linux`) | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_RVXA4XqANyC7aXm12WybluTFQ7u2cxvoClgln2MWxuk) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/glassweave/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/glassweave) · [Hub](https://www.raymonddeoliveira.com/software#glassweave) |
| **[StereoWeave](https://github.com/raydeoliveira/stereoweave)** | `793 KB` | Apple Silicon macOS EDID 3D/RGB-4:4:4 override, 8-layout Metal stereo weaver & MV-HEVC converter; display probe & EDID tools on Linux x86_64 | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_MrcR0NZr2XlxyaOUb0Mb1LfcYkpRB95tdMtpr1Okyyf) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/stereoweave/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/stereoweave) · [Hub](https://www.raymonddeoliveira.com/software#stereoweave) |
| **[LuxDMX](https://github.com/raydeoliveira/luxdmx)** | `1.0 MB` | Zero-driver Art-Net 4 & E1.31 sACN LAN lighting CLI & MCP: CIE `duv`/gels, cinema fixtures & atomic scenes (`macOS`/`Linux`) | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_Gk5jd6VHJSUwKgvf186L8EyTDH8s4OsNmQOvG491AaB) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/luxdmx/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/luxdmx) · [Hub](https://www.raymonddeoliveira.com/software#luxdmx) |
| **[Ergctl](https://github.com/raydeoliveira/ergctl)** | `2.12 MB` | Cross-OS FTMS & Concept2 PM5 CLI, live TUI, `.fit`/TCX/ZWO/MRC export & live bidirectional AI-coaching MCP server (`macOS`/`Linux`) | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_yZX7OxANm5KpsXGmC233dm9mMCtARhSPMuFjw0XfvhT) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/ergctl/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/ergctl) · [Hub](https://www.raymonddeoliveira.com/software#ergctl) |
| **[pdprobe](https://github.com/raydeoliveira/pdprobe)** | `212 KB` | C17 macOS & Linux USB-C PDO/cable bottleneck auditor, Power-Z KM003C / FNIRSI FNB58 telemetry & PD/PPS trigger | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_oS3ab3YwDFdjshc4Fd3dTqa6cGsnJKJyHUnlt2fWdQz) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/pdprobe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/pdprobe) · [Hub](https://www.raymonddeoliveira.com/software#pdprobe) |
| **[uvcpipe](https://github.com/raydeoliveira/uvcpipe)** | `225 KB` | Cross-OS C17 UVC HDMI capture, localhost MJPEG viewer & CH9329 serial HID CLI + MCP (`macOS`/`Linux`/`Windows`) | Free Eyes · [$19 Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c) Live HID | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/uvcpipe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/uvcpipe) · [Hub](https://www.raymonddeoliveira.com/software#uvcpipe) |
| **[gcodeguard](https://github.com/raydeoliveira/gcodeguard)** | `205 KB` | C17 preflight check for sliced 3D-printer G-code (Marlin, Prusa, Klipper, RepRapFirmware, Bambu): moves outside the bed, cold extrusion, EEPROM writes & truncated files; CLI + MCP (`macOS`/`Linux`/`Windows`) | Free | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/gcodeguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/gcodeguard) · [Hub](https://www.raymonddeoliveira.com/software#gcodeguard) |

### Agent Skills (`skills.sh`) & Official MCP Registry
- **Official MCP Registry (16/16 active):** [`io.github.raydeoliveira/*`](https://registry.modelcontextprotocol.io/v0.1/servers?version=latest&search=raydeoliveira)
- **Agent Skills:** Every repository ships a `SKILL.md` (`npx skills add raydeoliveira/<slug>`, e.g. `npx skills add raydeoliveira/qasmguard`, `npx skills add raydeoliveira/qecguard`, `npx skills add raydeoliveira/rfbench`, `npx skills add raydeoliveira/flightmortem`, `npx skills add raydeoliveira/dutybench`, `npx skills add raydeoliveira/uvcpipe`, `npx skills add raydeoliveira/pdprobe`).

---

## Elsewhere
- **Full Site & Advisory:** [raymonddeoliveira.com](https://www.raymonddeoliveira.com) · [About](https://www.raymonddeoliveira.com/about) · [Work with me](https://www.raymonddeoliveira.com/work-with-me)
- **Writing & Talks:** [raymonddeoliveira.com/writing](https://www.raymonddeoliveira.com/writing) · [The Open Log (Substack)](https://raymonddeoliveira.substack.com/)
- **Contact:** `contact@raymonddeoliveira.com`
