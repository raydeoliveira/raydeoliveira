# Raymond de Oliveira

I lead product at [Green](https://green.com). We’re building the AI agent I’d want on my side of a bank transaction.

Our redesign of document review at Klarity (now Within) cut support escalations by about 30%. Earlier I took small-business insurance products through approval in 51 jurisdictions at NEXT.

[More about my work](https://www.raymonddeoliveira.com/about) · [Advising founders](https://www.raymonddeoliveira.com/work-with-me) · [Essays and talks](https://www.raymonddeoliveira.com/writing) · [Email](mailto:contact@raymonddeoliveira.com)

## After hours

There’s a small problem with using remote desktop software to find out why a computer won’t boot. It has to boot first.

I wrote [UVCpipe](https://www.raymonddeoliveira.com/software/uvcpipe) to show the boot screen in a browser through a USB capture card. The demo runs without a card on Apple Silicon or x86-64 Linux.

```bash
brew install raydeoliveira/tap/uvcpipe
uvcpipe view --sim --port 0
```

The local URL shows color bars. Ctrl+C stops the viewer.

### Two browser demos

- My [RFBench](https://www.raymonddeoliveira.com/software/rfbench) example reflects 38.46% of the power. At 50 Ω and zero reactance, none comes back.
- [FlightMortem](https://www.raymonddeoliveira.com/software/flightmortem) compares two simulated batteries. Both read 25 V at rest. At 30 A one sags more than twice as much.

[All sixteen tools](https://www.raymonddeoliveira.com/software) · [Browser workbench](https://www.raymonddeoliveira.com/software#workbench) · [Glama](https://glama.ai/mcp/servers?query=author%3Araydeoliveira) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?version=latest&search=raydeoliveira)

<details>
<summary>Five hosted MCP servers, free calls and setup commands</summary>

Free calls need no account. Paid calls take USDC on Base via x402 or a Polar license key.

| Server | Free calls | Metered / Pro | Try Live | Glama & Links |
|---|---|---|---|---|
| **[Qasmguard](https://github.com/raydeoliveira/qasmguard)** | `q_lint_qasm`, `q_profile_circuit`, `q_simulate`, `q_pauli_group` | `$0.005–$0.02` / [$29 Pro](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj) | [Browser Demo](https://www.raymonddeoliveira.com/software#qasmguard-example) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/qasmguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/qasmguard) · [Apify](https://apify.com/raydeoliveira/qasmguard-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/qasmguard) |
| **[Qecguard](https://github.com/raydeoliveira/qecguard)** | `qec_lint_dem`, `qec_inspect_dem`, `qec_synth_dem`, `qec_sample_syndromes` | `$0.005–$0.015` / [$29 Pro](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9) | [Browser Demo](https://www.raymonddeoliveira.com/software#qecguard-example) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/qecguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/qecguard) · [Apify](https://apify.com/raydeoliveira/qecguard-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/qecguard) |
| **[RFBench](https://github.com/raydeoliveira/rfbench)** | `rf_smith_transform`, `rf_link_budget`, `rf_txline`, `rf_touchstone_analyze` | `$0.01–$0.02` / [$29 Pro](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA) | [Browser Demo](https://www.raymonddeoliveira.com/software/rfbench) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/rfbench/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/rfbench) · [Apify](https://apify.com/raydeoliveira/rfbench-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/rfbench) |
| **[FlightMortem](https://github.com/raydeoliveira/flightmortem)** | `fm_inspect_log`, `fm_power_health`, `fm_fft_spectrum`, `fm_crash_diagnose` | `$0.01–$0.015` / [$29 Pro](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO) | [Browser Demo](https://www.raymonddeoliveira.com/software/flightmortem) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/flightmortem/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/flightmortem) · [Apify](https://apify.com/raydeoliveira/flightmortem-mcp) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/flightmortem) |
| **[Spatial MCP Worker](https://github.com/raydeoliveira/spatial-mcp-worker)** | `spatial_link_budget`, `spatial_list_quirks` | `$0.005–$0.01` x402 / Bundle | [Workbench](https://www.raymonddeoliveira.com/software#workbench) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/spatial-mcp-worker) · [Connector](https://glama.ai/mcp/connectors/io.github.raydeoliveira/spatial-mcp-worker) · [Hub](https://www.raymonddeoliveira.com/software#spatial-mcp-worker) |

```bash
claude mcp add --transport http qasmguard https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http qecguard https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http rfbench https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http flightmortem https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp
claude mcp add --transport http spatial-mcp-worker https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp
```

</details>

<details>
<summary>Eleven local utilities, Homebrew and prices</summary>

Mac sizes are decimal. Homebrew uses the full name, as in `brew install raydeoliveira/tap/edidsmith`.

[Mac and Linux test results](https://www.raymonddeoliveira.com/software#verification) · The $49 [Spatial Bundle](https://www.raymonddeoliveira.com/software#bundle) covers EdidSmith, xrctl, DepthPipe and GlassWeave.

| Utility | Mac size / Runtime | What It Does | Free Core / Pro | Links |
|---|---|---|---|---|
| **[DutyBench](https://github.com/raydeoliveira/dutybench)** | `Python 3.11+` | Compares the same phase in two Joulescope CSVs. Did the radio draw more current or stay awake longer? | Free Eval | [Release](https://github.com/raydeoliveira/dutybench/releases/tag/v0.1.0) · [MCP Reg](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fdutybench-firmware-power/versions/latest) |
| **[EdidSmith](https://github.com/raydeoliveira/edidsmith)** | `1.12 MB` | Reads the modes a monitor advertises in its EDID and checks HDMI or DisplayPort bandwidth. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_pIMhrQJ83UQ82DxtgU7wU4yRWDOm9KHFbH32k35gjKV) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/edidsmith/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/edidsmith) · [Hub](https://www.raymonddeoliveira.com/software#edidsmith) |
| **[xrctl](https://github.com/raydeoliveira/xrctl)** | `182 KB` | Switches supported XREAL and VITURE glasses between 2D and 3D. Sensors only on Rokid and RayNeo. Tested with protocol fixtures. | Free Core / [$19 Pro](https://buy.polar.sh/polar_cl_xBuVDUMFZ51noqtr3hX44WD57cnL7LkElA3lL2Hy2Dc) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/xrctl/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/xrctl) · [Hub](https://www.raymonddeoliveira.com/software#xrctl) |
| **[DepthPipe](https://github.com/raydeoliveira/depthpipe)** | `960 KB` | Turns 2D clips into stereo pairs or MV-HEVC on Apple Silicon. File inspection on Linux. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_pM3CJwYQ9ilUfvBxDVLf0iMGnTBJltLssCFFj1YSozm) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/depthpipe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/depthpipe) · [Hub](https://www.raymonddeoliveira.com/software#depthpipe) |
| **[GlassWeave](https://github.com/raydeoliveira/glassweave)** | `959 KB` | Calculates lens pitch and slant for glasses-free 3D. Live webcam tracking on Mac. Supplied eye coordinates on Linux. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_RVXA4XqANyC7aXm12WybluTFQ7u2cxvoClgln2MWxuk) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/glassweave/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/glassweave) · [Hub](https://www.raymonddeoliveira.com/software#glassweave) |
| **[StereoWeave](https://github.com/raydeoliveira/stereoweave)** | `828 KB` | Converts between side-by-side 3D and MV-HEVC on Apple Silicon. Also checks EDID and bandwidth on Linux. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_MrcR0NZr2XlxyaOUb0Mb1LfcYkpRB95tdMtpr1Okyyf) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/stereoweave/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/stereoweave) · [Hub](https://www.raymonddeoliveira.com/software#stereoweave) |
| **[LuxDMX](https://github.com/raydeoliveira/luxdmx)** | `1.04 MB` | Sends lighting cues over Art-Net 4 or sACN on a local network. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_Gk5jd6VHJSUwKgvf186L8EyTDH8s4OsNmQOvG491AaB) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/luxdmx/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/luxdmx) · [Hub](https://www.raymonddeoliveira.com/software#luxdmx) |
| **[Ergctl](https://github.com/raydeoliveira/ergctl)** | `2.23 MB` | Connects to Bluetooth FTMS trainers and Concept2 PM5 monitors on Apple Silicon. Simulation and export on Linux. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_yZX7OxANm5KpsXGmC233dm9mMCtARhSPMuFjw0XfvhT) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/ergctl/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/ergctl) · [Hub](https://www.raymonddeoliveira.com/software#ergctl) |
| **[pdprobe](https://github.com/raydeoliveira/pdprobe)** | `269 KB` | Reads USB-C Power Delivery profiles. Supports Power-Z KM003C and FNIRSI FNB58 meters. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_oS3ab3YwDFdjshc4Fd3dTqa6cGsnJKJyHUnlt2fWdQz) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/pdprobe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/pdprobe) · [Hub](https://www.raymonddeoliveira.com/software#pdprobe) |
| **[uvcpipe](https://github.com/raydeoliveira/uvcpipe)** | `249 KB` | Shows HDMI video through a UVC card on Mac, Linux or Windows. Live input needs a CH9329 bridge. | Free Eyes · [$19 Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c) Live HID | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/uvcpipe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/uvcpipe) · [Setup](https://www.raymonddeoliveira.com/software/uvcpipe) |
| **[gcodeguard](https://github.com/raydeoliveira/gcodeguard)** | `210 KB` | Flags out-of-bounds moves and cold extrusion in G-code offline. No printer connection. | Free | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/gcodeguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/gcodeguard) · [Hub](https://www.raymonddeoliveira.com/software#gcodeguard) |


</details>

## Elsewhere

I’m writing [The Heart Machine](https://www.raymonddeoliveira.com/writing#books) for my descendants. Everybody else can [read it first](https://raymonddeoliveira.substack.com/).

[Website](https://www.raymonddeoliveira.com) · [X](https://x.com/rayofolives) · [contact@raymonddeoliveira.com](mailto:contact@raymonddeoliveira.com)
