---
id: "kariusnocr/karius-academic-system"
name: "kariusnocr/karius-academic-system"
url: "https://github.com/kariusnocr/karius-academic-system"
date: "2026-12-27"
source: "GitHub Search API"
category: "github_discovery"
kind: "mcp_server"
compatibility: 100
momentum: 45
risk: 50
integration_effort: 60
expected_gain: 87
composite: 70
replacement_target: ""
related_articles: [{"title":"xity4uu-a11y/nexus-agent-os","date":"2026-11-24","topic":"AI dev tools","similarity":0.274,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/AI dev tools/2026-11-24/12-xity4uu-a11y-nexus-agent-os.md"}]
pros: ["Recently updated (2026-12-27)","GitHub Actions/CI detected","README mentions tests or validation","README includes install commands"]
cons: ["License was not clearly detected by GitHub","Integration may take more than a quick install","README mentions telemetry/analytics"]
readme_quality: 100
has_ci: true
has_tests: true
setup_steps_count: 3
dependency_files: [{"name":"pyproject.toml","summary":"python project; deps requires, build-backend, name, version, description, readme, requires-python, license"}]
install_commands: ["git clone https://github.com/kariusnocr/karius-academic-system.git","pip install -e plugins/kas-plugin-study          # JSON Canvas 1.0 + FSRS v4.5 Flashcards","pip install -e plugins/kas-plugin-publishers     # EPUB 3.3 + PowerPoint .pptx + LaTeX/BibTeX","pip install -e plugins/kas-plugin-sync           # 3-way Bisync + HLC/CRDT + GitHub/Drive Deploy","pip install -e plugins/kas-plugin-cloud-backends # WebDAV + S3/R2/MinIO + rclone","pip install -e plugins/kas-plugin-watcher        # Real-time FS Watcher & V6 Naming Monitor"]
risk_flags: ["README mentions telemetry/analytics"]
status: "new"
---

# kariusnocr/karius-academic-system

KAS (Karius Academic System) — Quản trị tri thức, đa kho Local/Google Drive, FTS5 & AI/MCP Agent cho Windows và Android

URL: https://github.com/kariusnocr/karius-academic-system

## Why it matters
You saved an article on 2026-11-24 about AI dev tools; this candidate overlaps with "xity4uu-a11y/nexus-agent-os" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-12-27)
+ GitHub Actions/CI detected
+ README mentions tests or validation
+ README includes install commands

## Cons
- License was not clearly detected by GitHub
- Integration may take more than a quick install
- README mentions telemetry/analytics

## Repository Inspection
README quality: 100/100
CI detected: yes
Tests mentioned: yes
Setup steps estimate: 3

Dependency files:
- pyproject.toml: python project; deps requires, build-backend, name, version, description, readme, requires-python, license

Install commands found:
- git clone https://github.com/kariusnocr/karius-academic-system.git
- pip install -e plugins/kas-plugin-study          # JSON Canvas 1.0 + FSRS v4.5 Flashcards
- pip install -e plugins/kas-plugin-publishers     # EPUB 3.3 + PowerPoint .pptx + LaTeX/BibTeX
- pip install -e plugins/kas-plugin-sync           # 3-way Bisync + HLC/CRDT + GitHub/Drive Deploy
- pip install -e plugins/kas-plugin-cloud-backends # WebDAV + S3/R2/MinIO + rclone
- pip install -e plugins/kas-plugin-watcher        # Real-time FS Watcher & V6 Naming Monitor

Risk flags:
- README mentions telemetry/analytics

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
# Karius Academic System (KAS v2.0.0) — AI-Platform-First Knowledge & MCP Hub

> **Kho mã nguồn 100% thuần Python kéo trực tiếp vào các nền tảng AI** (**Antigravity**, **OpenAI Codex**, **Claude Code**, **Claude Desktop**, **Cursor**, **Gemini CLI / Gems**, **ChatGPT**, **Windsurf**) — không cần biên dịch hay cài đặt ứng dụng riêng.
>
> **Trang web chính thức:** <https://kariusnocr.github.io/karius-academic-system/>  
> **Kiến trúc & Quyết định:** [`docs/adr/ADR-019`](docs/adr/ADR-019-ai-platform-first-single-python-repo.md) · [`ADR-020`](docs/adr/ADR-020-unrestricted-multimodal-processing.md) · [`ADR-021`](docs/adr/ADR-021-sqlite-schema-v10-hybrid-rag-v2.md) · [`AGENTS.md`](AGENTS.md)

---

## 1. Điểm Nổi Bật (KAS v2.0.0)

| Thành phần | Mô tả kỹ thuật |
| :--- | :--- |
| **1-Command AI Platform Connect (`python_mcp_hub/`)** | Tự động cài đặt JSON/TOML chuẩn cho **7 nền tảng AI + 2 cấu hình dự án**: Antigravity, OpenAI Codex (`~/.codex/config.toml`), Claude Code (`.mcp.json` + `CLAUDE.md`), Claude Desktop, Cursor, Gemini CLI và Windsurf; chẩn đoán đồng loạt `kas connect doctor --all-installed`. |
| **Máy chủ MCP `2026-07-28` Bảo mật 3 Lớp & Async Progress** | **46 công cụ MCP lõi** (+ **14 công cụ** qua 5 optional plugins) + **6 tài nguyên** + **4 mẫu URI `kas://`** + **6 prompt học thuật** (hỗ trợ Multi-Agent Workflow presets), tích hợp `_meta.progressToken` (`notifications/progress`), `ResumableLocalJobRunner` (`.kas_jobs/`), chính sách `read_only` mặc định, cô lập `<untrusted_vault_data>` chống IPI & sổ cái `mcp_audit_log`. |
| **Hệ sinh thái 5 Optional Plugins (`plugins/`, Plugin API v2)** | Nạp động qua `importlib.metadata.entry_points(group="kas.plugins")` với **6 hook an toàn** (`file_parsers`, `smart_rules`, `mcp_tools`, `backends`, `ingestors`, `rag_rerankers`) cùng `kas plugins doctor` / `install`: `kas-plugin-sync`, `kas-plugin-cloud-backends`, `kas-plugin-watcher`, `kas-plugin-publishers`, `kas-plugin-study`. |
| **Digitizer SSOT `v1.5.0` (Apache-2.0, IR `2.3.0`)** | Hai ấn bản kỹ năng chuẩn hóa: **Compact** (**8 kỹ năng** cho Gemini Gems / ChatGPT / Claude Projects) và **Advanced** (**22 kỹ năng** tinh gọn cho Coding IDEs, bao gồm Web Archive & Exhaustive Video QA), đạt **20/20 cổng tổng hợp KAS-VN-DocBench v2**. |
| **SQLite WAL Schema v10 & Hybrid RAG v2 (`ADR-021`)** | Tự động sao lưu `kas.db.v9.bak` trước khi di trú `v9 -> v10` (`media_segments`, `document_tags`, `embedding_spaces`, `chunk_vectors_v2`); Structure-Aware Chunking, lập chỉ mục gia tăng `chunk_sha256`, lọc Tag-Only, trích dẫn mốc thời gian `[HH:MM:SS]`, và 2-stage Reranker tiếng Việt (tăng tốc NumPy + Ollama `bge-m3` / `bge-reranker-v2-m3`). |
| **Đa phương thức Không Giới Hạn -> Second Brain (`ADR-020`)** | `web_ingestor` v2 (HTML/MHTML/RSS/Sitemap + LaTeX/MathML/code + bảo vệ SSRF), `video_deep/` (quét cắt cảnh 100%, giải phẫu 9 vùng, parallel `max_workers`, scene cache, nhúng keyframe vào `.docx`/`.html`) và cầu nối tự xuất bản song song `.docx` + ghi chú Second Brain vào Knowledge Graph. |
| **Phân phối Minh bạch & Tự động Kiểm chuẩn** | 100% thuần Python 3.11+, phân phối qua **GitHub Releases + `pip install -e .`**, kèm `SHA256SUMS.txt`, **SBOM CycloneDX 1.5** (`scripts/generate_sbom.py`), **0 telemetry**, **0 phụ thuộc AGPL** (đã thay PyMuPDF bằng `pypdfium2`). |

---

## 2. Cài Đặt & Kết Nối Trong 2 Phút

### Bước 1 — Kéo kho & cài đặt lõi Python (Windows / macOS / Linux)

```bash
git clone https://github.com/kariusnocr/karius-academic-system.git
cd karius-academic-system
python3 -m pip install -e .
```

*(Tùy chọn mở rộng: `pip install -e ".[media]"` cho Pillow/NumPy tăng tốc Vector RAG, `.[digitizer]` cho `pypdfium2` + OpenCV, `.[drive-api]` cho Google Drive API, `.[rag]` cho `sqlite-vec`.)*

### Bước 2 — Kết nối 1 lệnh vào nền tảng AI bạn đang dùng

```bash
# Cài tự động cho cả 7 nền tảng (Antigravity, OpenAI Codex, Claude Code/Desktop, Cursor, Gemini CLI, Windsurf)
python3 python_mcp_hub/connect.py install --client all

# Hoặc chọn riêng từng nền tảng:
python3 python_mcp_hub/connect.py install --client antigravity
python3 python_mcp_hub/connect.py install --client codex          # Ghi nguyên tử vào ~/.codex/config.toml
python3 python_mcp_hub/connect.py install --client claude-code
python3 python_mcp_hub/connect.py install --client cursor
python3 python_mcp_hub/connect.py install --client gemini-cli
python3 python_mcp_hub/connect.py install --client windsurf

# Kiểm tra kết nối trực tiếp (live MCP 2026-07-28 stdio handshake)
python3 python_mcp_hub/connect.py doctor
```

> **Zero-Config cho Claude Code & OpenAI Codex (cấp dự án):**
> - **Claude Code** tự nhận diện [`.mcp.json`](.mcp.json) và [`CLAUDE.md`](CLAUDE.md) ngay khi mở thư mục dự án.
> - **OpenAI Codex** hỗ trợ cấu hình cục bộ bằng `python3 python_mcp_hub/connect.py install --client codex-project` (tham khảo [`.codex/config.toml.example`](.codex/config.toml.example)).

### Bước 3 — Kết nối kho tài liệu & kiểm tra sức khỏe hệ thống

```bash
kas vault add "Hoc Thuat" "$HOME/TaiLieu"
kas quet --tang-cuong
kas doctor          # Kiểm tra Python, OCR, SQLite & Ollama dense embeddings (gợi ý `ollama pull bge-m3`)
kas connect status
```

### (Tùy chọn) Cài đặt thêm Optional Plugins (`plugins/`)

```bash
# Cài từng plugin cần dùng (tự động phát hiện qua `kas.plugins` entry points):
pip install -e plugins/kas-plugin-study          # JSON Canvas 1.0 + FSRS v4.5 Flashcards
pip install -e plugins/kas-plugin-publishers     # EPUB 3.3 + PowerPoint .pptx + LaTeX/BibTeX
pip install -e plugins/kas-plugin-sync           # 3-way Bisync + HLC/CRDT + GitHub/Drive Deploy
pip install -e plugins/kas-plugin-cloud-backends # WebDAV + S3/R2/MinIO + rclone
pip install -e plugins/kas-plugin-watcher        # Real-time FS Watcher & V6 Naming Monitor
kas plugins list
```

---

## 3. Dùng Bộ Kỹ Năng Digitizer SSOT Trên Chat AI (Gemini Gems / ChatGPT / Claude Projects)

Kho [`digitizer_ssot/`](digitizer_ssot/README.md) được biên dịch sẵn thành 2 ấn bản sạch, không cần cài Python khi dùng trên nền tảng Chat Web:

- **Compact Edition (8 kỹ năng):** [`digitizer_ssot/editions/compact/`](digitizer_ssot/editions/compact/) — tối ưu cho Gemini Gems, ChatGPT Projects, Claude Projects.
- **Advanced Edition (22 kỹ năng):** [`digitizer_ssot/editions/advanced/`](digitizer_ssot/editions/advanced/) — đầy đủ bộ kỹ năng kiểm chuẩn số hóa & đa phương thức (SSOT `v1.5.0`, IR `2.3.0`) cho Antigravity, Codex, Claude Code, Cursor.

Kiểm chứng toàn vẹn cục bộ:
```bash
python3 digitizer_ssot/compiler/kas_dist_compiler.py --verify
PYTHONPATH=src python3 benchmarks/kas_vn_docbench/run_benchmark.py
PYTHONPATH=src python3 benchmarks/rag_scale_bench.py --scales 1000,10000
```

---

## 4. Cấu Trúc Kho Mã Nguồn

```text
karius-academic-system/
├── .mcp.json                       # Auto-discovery MCP cho Claude Code / IDE
├── .codex/config.toml.example      # Mẫu cấu hình OpenAI Codex (TOML)
├── CLAUDE.md                       # Ngữ cảnh tác tử cho Claude Code / AI Agents
├── AGENTS.md                       # Quy chuẩn kỹ thuật & Quality Gates
├── LICENSE                         # Chính sách Giấy phép Dual-Track (gốc)
├── THIRD_PARTY_NOTICES.md          # Ghi nhận đầy đủ thư viện bên thứ ba (không AGPL)
├── python_mcp_hub/                 # Máy chủ MCP stdio & trình cài kết nối 7 nền tảng AI
├── src/karius_academic_system/     # Lõi học thuật Python (SQLite v10, Hybrid RAG v2, ops/kg, ops/file_studio_pkg, ai/tool_domains, studio/media/video_deep, cli)
├── plugins/                        # 5 gói optional plugins chuẩn `kas.plugins` API v2 (+14 MCP tools & cloud backends)
├── digitizer_ssot/                 # Hệ kỹ năng số hóa học thuật SSOT v1.5.0 (22 Advanced / 8 Compact, IR 2.3.0, Apache-2.0)
├── benchmarks/                     # KAS-VN-DocBench v2 (20/20 synthetic gates) & rag_scale_bench.py (1k–50k chunks + VI MRR/nDCG)
├── scripts/                        # verify_security_gate.py, export_website_catalog.py, generate_sbom.py (CycloneDX 1.5)
├── website/                        # Trang web chính thức GitHub Pages (song ngữ VI/EN, đồng bộ tự động từ mã nguồn)
├── docs/                           # USER_GUIDE.md, DEVELOPER_GUIDE.md, MIGRATION_v1_to_v2.md & ADRs (ADR-001..ADR-021)
└── tests/                          # Bộ kiểm thử tự động thuần Python (pytest)
```

---

## 5. Chính Sách Giấy Phép (Dual-Track Licensing)

| Track | Phạm vi | Giấy phép | Tài liệu chính thức |
| :--- | :--- | :--- | :--- |
| **Track 1 — Core, Hub & Plugins** | `src/`, `python_mcp_hub/`, `plugins/`, `scripts/`, `website/`, `tests/` | **Proprietary — All Rights Reserved** | [`LICENSE`](LICENSE) |
| **Track 2 — Digitizer SSOT** | `digitizer_ssot/` (22 Advanced & 8 Compact skills, IR 2.3.0, schemas, prompts, compiler) | **Apache License 2.0** | [`digitizer_ssot/LICENSE`](digitizer_ssot/LICENSE) · [`digitizer_ssot/LICENSE-NOTICE.md`](digitizer_ssot/LICENSE-NOTICE.md) |
| **Third-Party Stack** | Toàn bộ phụ thuộc Python (MIT/BSD/Apache; đã loại bỏ AGPL `pymupdf`, thay bằng `pypdfium2`) | **100% Permissive** | [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |

---

## 6. Kiểm Thử & Quality Gates (Dành Cho Phát Triển)

```bash
python3 -m pip install -e ".[media,dev]"
python3 scripts/verify_security_gate.py
python3 scripts/generate_sbom.py --verify-only
python3 scripts/export_website_catalog.py --check
ruff check src python_mcp_hub tests scripts plugins digitizer_ssot/subprograms_core digitizer_ssot/compiler benchmarks/kas_vn_docbench
mypy src python_mcp_hub plugins
python3 -m pytest -m "not e2e"
python3 digitizer_ssot/compiler/kas_dist_compiler.py --verify
PYTHONPATH=src python3 benchmarks/kas_vn_docbench/run_benchmark.py
PYTHONPATH=src python3 benchmarks/rag_scale_bench.py --scales 1000,10000
python3 python_mcp_hub/connect.py doctor
```

