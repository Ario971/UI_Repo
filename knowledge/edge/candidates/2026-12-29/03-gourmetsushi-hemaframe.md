---
id: "gourmetsushi/hemaframe"
name: "GourmetSushi/Hemaframe"
url: "https://github.com/GourmetSushi/Hemaframe"
date: "2026-12-29"
source: "GitHub Search API"
category: "github_discovery"
kind: "mcp_server"
compatibility: 90
momentum: 45
risk: 32
integration_effort: 44
expected_gain: 87
composite: 72
replacement_target: ""
related_articles: [{"title":"Foreseas/Poneglyph","date":"2026-12-13","topic":"AI dev tools","similarity":0.184,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-12-13/13-foreseas-poneglyph.md"}]
pros: ["Recently updated (2026-12-29)","Apache-2.0 license","GitHub Actions/CI detected","README mentions tests or validation"]
cons: ["README includes remote script execution pattern"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 1
dependency_files: [{"name":"package.json","summary":"deps @modelcontextprotocol/sdk, zod; scripts none"}]
install_commands: ["npm ci --ignore-scripts"]
risk_flags: ["README includes remote script execution pattern"]
status: "new"
---

# GourmetSushi/Hemaframe

Local Windows packet analyzer written in Blood. Inspect live Npcap traffic, compare conversations and verify frame evidence over read-only MCP.

URL: https://github.com/GourmetSushi/Hemaframe

## Why it matters
You saved an article on 2026-12-13 about AI dev tools; this candidate overlaps with "Foreseas/Poneglyph" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-29)
+ Apache-2.0 license
+ GitHub Actions/CI detected
+ README mentions tests or validation

## Cons
- README includes remote script execution pattern

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 1

Dependency files:
- package.json: deps @modelcontextprotocol/sdk, zod; scripts none

Install commands found:
- npm ci --ignore-scripts

Risk flags:
- README includes remote script execution pattern

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Hemaframe

Find the conversation that changed, then check the bytes that prove it. Hemaframe is a local packet analyzer for Windows. Its native desktop, capture pipeline, CLI, comparison engine and read-only MCP server are written in [Blood](https://github.com/anomalyco/blood).

**[Download Windows x64 · desktop + CLI](https://github.com/GourmetSushi/Hemaframe/releases/download/v0.5.0-alpha.1/Hemaframe-native-windows-x64.zip)** · [SHA-256](https://github.com/GourmetSushi/Hemaframe/releases/download/v0.5.0-alpha.1/SHA256SUMS.txt) · [Release notes](https://github.com/GourmetSushi/Hemaframe/releases/tag/v0.5.0-alpha.1) · [Build and tests](native/README.md)

**0.5.0-alpha.1 is unsigned and intended for trusted lab captures.** Extract the whole ZIP and open `Hemaframe.exe`. The built-in trace works offline. No Wireshark, browser, Node.js or driver is needed to inspect it.

![Frame 6 in the native desktop: destination port 80 selected alongside bytes 00 50](native/workspace.png)

### Try it in the demo

1. Type `http` and press Enter. Select frame 6, then **Destination port**. The highlighted `00 50` is port 80 in network byte order. Press **F2** to isolate the TCP stream. **Esc** clears the filter.
2. **F4** opens your current trace. **F3** takes a baseline and shows frames from TCP or UDP conversations absent from it. This compares bidirectional tuples, not content changes. A changed port counts as a new conversation. Check the excluded-frame warning before drawing conclusions.
3. For an agent, run `hemaframe-cli.exe --mcp demo.pcap` through a trusted stdio client. Ask for matching frame IDs with `filter_frames`, then verify one with `frame_evidence`. The client cannot start capture, choose another file or retrieve raw payloads. Filter answers can still reveal sensitive metadata.

### Record on an authorized interface

Native capture supports Ethernet and loopback in non-promiscuous mode. Install [Npcap](https://npcap.com/#download) separately. Press **F5**, choose the interface with the arrow keys and enter a capture filter such as `udp port 53000`. Press **F5** again and choose a new local PCAP. Generate matching traffic. **F7** pauses the display, not recording. **F8** stops and **F9** reopens the file.

![Generated loopback traffic in the downloaded app: one packet, three packets, two filtered matches and all three reopened](native/loopback.gif)

*Four snapshots of a controlled loopback test, spaced for readability. No physical interface was recorded.*

### What the alpha can handle

Each saved packet adds one index entry. Changing a display filter checks indexed metadata instead of reading the entire file again. Three short loopback runs recorded all 40,000 tagged datagrams per run at roughly 16,000 packets/s. [Raw results, including the earlier loss and reproduction steps](native/README.md#controlled-capture-measurement). This measures a short local burst, not overall speed versus Wireshark.

[Compare the same TCP filter against TShark](native/README.md#same-filter-checked-results), with every matching frame and endpoint checked.

[Segmented recording](native/README.md#segmented-recording-source-builds-after-alpha1) is in source builds only. Use F11 during setup for multiple bounded files with no automatic deletion. [The 610-second loopback test](native/README.md#sustained-loopback-results) verified 3,660,000 generated UDP packets across 147 files, with zero reported drops.

In the alpha.1 download, live sessions stop at 100,000 packets or 64 MiB. Offline indexing is in memory, up to 250,000 records. Use local ASCII paths. Wireshark remains the better choice for broad dissection, complex filters, extensive statistics and mature TCP analysis. The native target uses Windows APIs directly. Python and JavaScript remain in build and test tooling, and the earlier mixed-language apps are retained below.

[Ranked parity tests](PARITY.md) · [Native guide](native/README.md) · [Apache-2.0](LICENSE) · [Stable releases](https://github.com/GourmetSushi/Hemaframe/releases/latest)

<details>
<summary>Earlier 0.4 beta and 0.3 stable: WinForms, web comparison and JavaScript MCP</summary>

Inspect live packets on Windows, follow a TCP stream or compare two traces locally. The Blood CLI reads saved captures without Wireshark.

**[Download Windows x64 live preview](https://github.com/GourmetSushi/Hemaframe/releases/download/v0.4.0-beta.1/Hemaframe-windows-x64.zip)** · [CLI only](https://github.com/GourmetSushi/Hemaframe/releases/download/v0.4.0-beta.1/Hemaframe-cli-windows-x64.zip) · [Checksums and release notes](https://github.com/GourmetSushi/Hemaframe/releases/tag/v0.4.0-beta.1)

[Latest stable release](https://github.com/GourmetSushi/Hemaframe/releases/latest) · [Quick start](WORKBENCH.md) · [Filter measurements](BENCHMARKS.md)

The live inspector is a **0.4 preview**. The older stable 0.3 ZIP has the record-then-open workbench. Extract the full preview ZIP and run **Hemaframe.exe**. The binaries are unsigned.

![Hemaframe packet inspector with synthetic DNS and HTTP frames](inspector.png)

### Try it

1. **Without a driver:** click Demo, filter `tcp.port == 80 && http`, then select a port to see the matching bytes. Streams & export opens the separate workbench. Follow stream 0 there to read the demo request and response.
2. **With [Npcap](https://npcap.com/):** select an authorized interface, narrow Capture BPF to your own test traffic, and choose a new `.pcap` file. Click Start capture. Pause display to inspect a frame without stopping the recorder. Press F8 to stop, then Reopen. A blank capture filter saves all visible traffic, not just displayed rows.
3. **To compare:** click Compare, then Show new flows. Click HTTP for the supporting frame. The optional local MCP server can report field ranges without returning packet contents.

![Loopback test: three UDP packets arrive, disappear under a TCP display filter, then reappear before Stop](live-inspector.gif)

The clip uses generated loopback traffic. It shows selected application frames, not real-time playback. The live inspector rescans complete PCAP prefixes and is intended for short investigations. Defaults: 25,000 packets or 64 MiB. The grid accepts up to 100,000 matches; use the paged workbench or CLI for larger results. Physical traffic and sustained throughput are unverified.

| Component | What actually runs |
| --- | --- |
| hemaframe-cli.exe (also FrameIndex.exe) | Blood reads PCAP/PCAPNG, labels packets, calculates field boundaries, evaluates a filter subset and reconstructs bounded TCP previews. |
| Windows inspector | WinForms calls Npcap directly in non-promiscuous mode and writes PCAP. A background Blood CLI query supplies the table. No dumpcap needed for this path. |
| Streams & export | The existing paged workbench retains optional TShark filters, registry lookup and the short dumpcap fallback. |
| Compare | WebView2 with JavaScript and Blood WebAssembly. The optional Node MCP server shares this small-file parser, not the native CLI. |

Three Wireshark reports influenced the design: [keep the followed stream isolated](https://gitlab.com/wireshark/wireshark/-/work_items/21889), [preserve filters across switches](https://gitlab.com/wireshark/wireshark/-/work_items/21731) and [keep navigation available while exporting](https://gitlab.com/wireshark/wireshark/-/work_items/20840). Hemaframe preserves engine drafts, not profile macros, and exports rows, not SMB objects. For deep dissection use Wireshark. This project does not claim feature parity.

![Comparing synthetic DNS and HTTP traffic](preview.png)

### Try the comparison

The demo compares eight synthetic packets against the first two DNS packets. **Show new flows** isolates packets 3–8. Click **HTTP** in the sidebar to jump to frame 6. Pick a field to highlight its bytes.

Open your own current capture, then **Choose baseline**. The sidebar compares whole captures, not the filtered view. A flow is an unordered pair of IP/port endpoints plus TCP or UDP. A changed ephemeral port counts as new. A new flow is not evidence of an attack. The protocol table counts the most specific decoded label per packet, so HTTP frames do not also count toward TCP.

1. The built-in synthetic sample opens automatically. Press `/`, enter `port:53` and select a DNS packet. Click a field and watch the hex and ASCII highlights.
2. Press Escape in the filter, then use the arrow keys in the packet list. Pick an HTTP packet and **Isolate conversation** to see both directions of its endpoint tuple. This is not TCP stream reassembly.
3. Drop a capture you are authorized to inspect. Combine terms with spaces: `proto:tcp port:80`, `ip:192.0.2.1`, `no:4` or free text. Addresses match the displayed form. This is not Wireshark filter syntax.

### Optional MCP server

Separate from the desktop window. Clone the repository, use Node.js 22 or later and run `npm ci --ignore-scripts` in the checkout. Test with `node client.test.mjs`. For a stdio client, replace the example path with the absolute path to your copy:

```json
{"mcpServers":{"hemaframe":{"command":"node","args":["C:/tools/Hemaframe/mcp.mjs","--demo"]}}}
```

Ask: “Compare protocol counts. Cite the first HTTP frame and give the offset and length of its first line.” For authorized files, replace `"--demo"` with `"C:/lab/current.pcapng", "C:/lab/baseline.pcapng"`. Baseline is optional. Restart the server to change captures.

- `capture_summary` reports protocol counts, first frame references and up to 50 new frame numbers.
- `frame_evidence` takes a 1-based packet number and returns protocol, length and zero-based field ranges. No tool accepts a file path or returns payloads, field values, addresses or raw text. The operator selects the files at startup. The server is not a sandbox for other tools in your agent.
- Even counts and lengths may be sensitive. Use a trusted local client for private data. Cloud agents may send tool results to their provider.

### Comparison viewer and MCP limits

- Small captures: up to 32 MiB, 30,000 packets, 256 KiB per packet and 100,000 blocks. Parsing is synchronous. Use a dedicated analyzer for large files, live capture, stream reconstruction or decryption.
- Classic pcap and pcapng enhanced/obsolete packet blocks. Simple packet blocks are unsupported. Not a file validator. Ethernet/VLAN and raw IP (101); partial ARP, IPv4/6, ICMP, TCP and UDP. Blood recognizes uncompressed DNS questions, DHCPv4 message types, HTTP/1 first lines and complete TLS record headers within a TCP segment. Labels are heuristic. No TLS decryption. No checksum verification. The synthetic demo is for exploring the UI, not replay.
- The viewer has no upload feature or remote dependencies. Use a trusted browser profile. JSON exports contain addresses and summaries, which may be sensitive even without raw packets. Do not attach real private captures to bug reports. Use minimal synthetic examples with expected and observed behavior.

### Build and check

Blood 0.0.25 compiles the packet layer decoder to WebAssembly. JavaScript reads capture containers and renders the interface. The checked-in WASM lets you skip the first command. Use a recent Node.js, no npm packages.

```sh
blood build --cdylib --target wasm32-unknown-unknown -o core.wasm
node check.mjs && node spec.mjs && node evidence.test.mjs && node build.mjs
```

For the native CLI use `cd indexer`, `python build.py .` and `python test.py` with Blood 0.0.25, LLVM clang and MinGW GCC on Windows x64. Return to the repository root for packaging.

Optional: `python browser_test.py` drives Edge on Windows and refreshes the screenshot. `python windows.py` downloads a hash-pinned WebView2 SDK, builds the Windows ZIP with .NET Framework and tests the desktop window. `python fixtures.py` uses curl to fetch four pinned public Wireshark test captures into temporary storage and checks packet counts. No third-party captures are bundled.

For desktop tests, extract the archive, then run `python offline_test.py path/to/Hemaframe.exe`. On a Windows host with Npcap, `python live_test.py path/to/Hemaframe.exe` explicitly starts loopback capture with a filter restricted to the test sockets. No network capture runs in hosted CI.

Independent project, not affiliated with Wireshark. Apache-2.0 for original code; see `blood-notices/` for third-party terms.

</details>
