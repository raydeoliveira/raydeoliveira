# Raymond de Oliveira

I’m VP Product at [Green](https://green.com) in San Francisco. I work on AI agents for the person with money in the bank.

At Klarity, now Within, I built evaluations for the models reading accounting documents. Support escalations fell by about 30% after we redesigned the workflows. Earlier, at NEXT Insurance, I took small-business products through approval in 51 jurisdictions.

[More about my work](https://www.raymonddeoliveira.com/about) · [Advising founders](https://www.raymonddeoliveira.com/work-with-me) · [Essays and talks](https://www.raymonddeoliveira.com/writing) · [Email](mailto:contact@raymonddeoliveira.com)

## What I build on my own time

There’s a small problem with using remote desktop software to find out why a computer won’t boot. It has to boot first.

I wrote [UVCpipe](https://www.raymonddeoliveira.com/software/uvcpipe) to show that screen in a browser through a USB capture card. I tested the viewer with a simulated signal. You can try it without a card on an Apple Silicon Mac or an x86-64 Linux machine.

```bash
brew install raydeoliveira/tap/uvcpipe
uvcpipe view --sim --port 0
```

The command prints a local address. You should see color bars in your browser. Ctrl+C stops the viewer.

Two of my other tools run in a browser with the sample data already filled in.

- [RFBench](https://www.raymonddeoliveira.com/software/rfbench) shows how much power comes back from an antenna. The example reflects 38.46%. At 50 Ω resistance and zero reactance it reflects none.
- [FlightMortem](https://www.raymonddeoliveira.com/software/flightmortem) compares two simulated batteries that look identical at rest. At 30 amps one sags by more than twice as much as the other.

[All sixteen tools](https://www.raymonddeoliveira.com/software) · [Browser workbench](https://www.raymonddeoliveira.com/software#workbench) · [Glama](https://glama.ai/mcp/servers?query=author%3Araydeoliveira) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?version=latest&search=raydeoliveira)

<details>
<summary>Five hosted MCP servers, free calls and setup commands</summary>

These run over HTTPS on Cloudflare Workers. You can try the free calls without an account. For paid calls I accept USDC on Base through x402 or a license key through Polar.

| Server | Free Tools (No Auth Required) | Metered / Pro | Try Live | Glama & Links |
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

Sizes below are for the Apple Silicon executables in decimal units. Homebrew uses the full name. For example, `brew install raydeoliveira/tap/edidsmith` installs the EDID parser.

The [platform and testing notes](https://www.raymonddeoliveira.com/software#verification) cover the differences between the Mac and Linux builds. The [Spatial Bundle](https://www.raymonddeoliveira.com/software#bundle) includes EdidSmith, xrctl, DepthPipe and GlassWeave for $49.

| Utility | Mac size / Runtime | What It Does | Free Core / Pro | Links |
|---|---|---|---|---|
| **[DutyBench](https://github.com/raydeoliveira/dutybench)** | `Python 3.11+` | A radio can drain a battery faster by spending more time awake. DutyBench compares matching phases in Joulescope CSV files. Firmware power profiling by CLI or MCP. | Free Eval | [Release](https://github.com/raydeoliveira/dutybench/releases/tag/v0.1.0) · [MCP Reg](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.raydeoliveira%2Fdutybench-firmware-power/versions/latest) |
| **[EdidSmith](https://github.com/raydeoliveira/edidsmith)** | `1.12 MB` | Which modes did the monitor advertise? EdidSmith is an EDID parser and MCP server for macOS and Linux. It checks HDMI and DisplayPort bandwidth. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_pIMhrQJ83UQ82DxtgU7wU4yRWDOm9KHFbH32k35gjKV) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/edidsmith/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/edidsmith) · [Hub](https://www.raymonddeoliveira.com/software#edidsmith) |
| **[xrctl](https://github.com/raydeoliveira/xrctl)** | `182 KB` | An AR glasses MCP server and CLI. Switch supported XREAL and VITURE models between 2D and 3D. Rokid and RayNeo support is limited to sensors. Tested with protocol fixtures. | Free Core / [$19 Pro](https://buy.polar.sh/polar_cl_xBuVDUMFZ51noqtr3hX44WD57cnL7LkElA3lL2Hy2Dc) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/xrctl/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/xrctl) · [Hub](https://www.raymonddeoliveira.com/software#xrctl) |
| **[DepthPipe](https://github.com/raydeoliveira/depthpipe)** | `960 KB` | Convert 2D video to a stereo pair or encode MV-HEVC on Apple Silicon. On Linux the CLI and MCP server can inspect a file and report its video metadata. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_pM3CJwYQ9ilUfvBxDVLf0iMGnTBJltLssCFFj1YSozm) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/depthpipe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/depthpipe) · [Hub](https://www.raymonddeoliveira.com/software#depthpipe) |
| **[GlassWeave](https://github.com/raydeoliveira/glassweave)** | `959 KB` | Calibrate lens pitch and slant for a glasses-free 3D display. Live eye tracking uses a UVC webcam on macOS. On Linux you can supply eye coordinates. CLI and MCP server. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_RVXA4XqANyC7aXm12WybluTFQ7u2cxvoClgln2MWxuk) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/glassweave/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/glassweave) · [Hub](https://www.raymonddeoliveira.com/software#glassweave) |
| **[StereoWeave](https://github.com/raydeoliveira/stereoweave)** | `828 KB` | Convert between side-by-side 3D and MV-HEVC spatial video on an Apple Silicon Mac. The CLI and MCP server also inspect EDIDs and check display bandwidth on Linux. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_MrcR0NZr2XlxyaOUb0Mb1LfcYkpRB95tdMtpr1Okyyf) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/stereoweave/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/stereoweave) · [Hub](https://www.raymonddeoliveira.com/software#stereoweave) |
| **[LuxDMX](https://github.com/raydeoliveira/luxdmx)** | `1.04 MB` | A DMX lighting MCP server and CLI for macOS and Linux. LuxDMX sends cues over the local network with Art-Net 4 or sACN. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_Gk5jd6VHJSUwKgvf186L8EyTDH8s4OsNmQOvG491AaB) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/luxdmx/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/luxdmx) · [Hub](https://www.raymonddeoliveira.com/software#luxdmx) |
| **[Ergctl](https://github.com/raydeoliveira/ergctl)** | `2.23 MB` | A workout dashboard and MCP server for Bluetooth FTMS trainers and Concept2 PM5 monitors. Live connections require an Apple Silicon Mac. Linux supports simulation and export. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_yZX7OxANm5KpsXGmC233dm9mMCtARhSPMuFjw0XfvhT) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/ergctl/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/ergctl) · [Hub](https://www.raymonddeoliveira.com/software#ergctl) |
| **[pdprobe](https://github.com/raydeoliveira/pdprobe)** | `269 KB` | Is the USB-C charger limiting power, or is it the cable? Read Power Delivery profiles on macOS and Linux. The CLI and MCP server also work with Power-Z KM003C and FNIRSI FNB58 meters. | Free Core / [$29 Pro](https://buy.polar.sh/polar_cl_oS3ab3YwDFdjshc4Fd3dTqa6cGsnJKJyHUnlt2fWdQz) | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/pdprobe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/pdprobe) · [Hub](https://www.raymonddeoliveira.com/software#pdprobe) |
| **[uvcpipe](https://github.com/raydeoliveira/uvcpipe)** | `249 KB` | See another computer’s boot screen in a browser. UVCpipe is an HDMI capture MCP server and CLI for USB UVC cards on macOS, Linux and Windows. Keyboard and mouse control require a CH9329 bridge. | Free Eyes · [$19 Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c) Live HID | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/uvcpipe/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/uvcpipe) · [Setup](https://www.raymonddeoliveira.com/software/uvcpipe) |
| **[gcodeguard](https://github.com/raydeoliveira/gcodeguard)** | `210 KB` | An offline G-code preflight checker for 3D printers. Catch moves beyond the bed and cold extrusion before printing. The CLI and MCP server never send commands to the printer. | Free | [![Glama](https://glama.ai/mcp/servers/raydeoliveira/gcodeguard/badges/score.svg)](https://glama.ai/mcp/servers/raydeoliveira/gcodeguard) · [Hub](https://www.raymonddeoliveira.com/software#gcodeguard) |


</details>

## Elsewhere

I’m writing [The Heart Machine](https://www.raymonddeoliveira.com/writing#books) for my descendants. I publish installments on [The Open Log](https://raymonddeoliveira.substack.com/).

[Website](https://www.raymonddeoliveira.com) · [X](https://x.com/rayofolives) · [contact@raymonddeoliveira.com](mailto:contact@raymonddeoliveira.com)
