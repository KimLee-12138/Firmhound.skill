# FirmHound — IoT Firmware Vulnerability Hunting Skill

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](SKILL.md)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-lightgrey)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

A reusable, **local-only** automated pipeline for discovering vulnerabilities in router and IoT firmware — from firmware binary to structured vulnerability analysis report in minutes.

> ⚠️ **SAFETY**: All analysis is local-only. Never targets real devices. Never makes network requests.

---

## 🎯 What It Does

FirmHound automates the tedious parts of firmware security analysis:

1. **Firmware Unpacking** — Multi-layer extraction (binwalk → dd + unsquashfs → sasquatch fallback)
2. **Web Entry Discovery** — Enumerate CGI, PHP, Lua, UPnP (GENA/SOAP/SSDP) entry points
3. **Auth Boundary Analysis** — 3-layer cross-validation (HTTP route → C handler → PHP)
4. **Dangerous Function Scanning** — C binary import table + PHP source pattern matching
5. **8-Dimension Risk Scoring** — Quantified P-I-D-C-F-S-V-E scoring (max 23) with priority ranking
6. **Validation Planning** — Local QEMU/FirmAE validation plans with harmless marker commands
7. **16-Section Auto Report** — Structured Markdown report with [AUTO]/[AGENT] markers

**Validated against**: D-Link DIR-859 FW105b03 (MIPS32 BE, uClibc, DLOB encrypted firmware) — correctly identified CVE-2019-17621 (gena.cgi command injection) as CRITICAL.

---

## 📂 Directory Structure

```
FirmHound/
├── SKILL.md                              # Claude Code Skill entry point
├── README.md                             # This file
├── scripts/                              # Executable analysis scripts (6)
│   ├── collect_firmware_info.sh          #   Step 01: Firmware hashing & metadata
│   ├── unpack_firmware.sh                #   Step 02: 3-tier firmware extraction
│   ├── scan_web_entries.sh               #   Step 05: Web/CGI/UPnP entry enumeration
│   ├── scan_dangerous_patterns.sh        #   Step 06-07: Auth boundary + dangerous functions
│   ├── rank_candidates.py                #   Step 08: 8-dim risk scoring & ranking
│   └── generate_report_skeleton.py       #   Step 10: 16-section auto report generation
├── references/                           # Reference documentation (9)
│   ├── safety_rules.md                   #   Mandatory safety boundaries
│   ├── firmware_unpacking.md             #   Firmware format strategies
│   ├── web_entry_identification.md       #   Entry point discovery methodology
│   ├── auth_boundary_analysis.md         #   3-layer auth validation framework
│   ├── dangerous_function_dataflow.md    #   7-layer dataflow tracing framework
│   ├── risk_scoring.md                   #   8-dim scoring system (max 23)
│   ├── local_emulation_validation.md     #   QEMU/FirmAE validation guide
│   ├── report_template.md                #   16-section report template
│   └── deliverables_checklist.md         #   Phase deliverables checklist
└── examples/
    └── example_config.yaml               #  18-field configuration template
```

**Total**: ~8,200 lines (4,270 script + 3,930 reference)

---

## 🚀 Quick Start

### Prerequisites

| Tool | Purpose | Install |
|------|---------|---------|
| `bash` 4.0+ | Shell script runtime | Built-in |
| `python3` 3.8+ | Python scripts | Built-in |
| `file`, `strings`, `xxd`, `hexdump` | Binary analysis | Built-in |
| `readelf` (binutils) | ELF security checks | `apt install binutils` |
| `binwalk` | Firmware structure scan | `pip install binwalk` |
| `sasquatch` | SquashFS LZMA unpack | [devttys0/sasquatch](https://github.com/devttys0/sasquatch) |
| `unsquashfs` | SquashFS standard unpack | `apt install squashfs-tools` |

### Verify Environment

```bash
for cmd in bash python3 file strings xxd readelf; do
    command -v $cmd >/dev/null 2>&1 && echo "[✓] $cmd" || echo "[✗] $cmd (needs install)"
done
python3 -m binwalk --version 2>/dev/null && echo "[✓] binwalk" || echo "[✗] binwalk"
unsquashfs -version 2>/dev/null && echo "[✓] unsquashfs" || echo "[✗] unsquashfs"
```

### One-Command Full Pipeline

```bash
# Configuration
SCRIPTS="./scripts"
FW="/path/to/firmware.bin"
ROOTFS="/path/to/pre-extracted/squashfs-root"  # optional, if auto-unpack fails
OUT="/path/to/output"

# Step 01 — Firmware info collection
bash "$SCRIPTS/collect_firmware_info.sh" "$FW" "$OUT"

# Step 02 — Firmware unpacking
bash "$SCRIPTS/unpack_firmware.sh" "$FW" "$OUT"
# If unpack fails: echo "$ROOTFS" > "$OUT/notes/rootfs_path.txt"

# Step 05 — Web/CGI/UPnP entry scanning
bash "$SCRIPTS/scan_web_entries.sh" "$ROOTFS" "$OUT"

# Step 06-07 — Auth boundary + dangerous function scanning
bash "$SCRIPTS/scan_dangerous_patterns.sh" "$ROOTFS" "$OUT"

# Step 08 — Risk scoring & ranking
python3 "$SCRIPTS/rank_candidates.py" -i "$OUT/handlers.txt" -f text -o "$OUT" --no-json

# Step 10 — Auto report generation
python3 "$SCRIPTS/generate_report_skeleton.py" \
    -o "$OUT" --vendor <VENDOR> --model <MODEL> --version <VERSION>
```

**Total runtime**: ~2 minutes for a typical router firmware.

---

## 📊 8-Dimension Risk Scoring

| Dim | Name | Range | What It Measures |
|-----|------|-------|------------------|
| **P** | Preauth | 0–3 | Can the endpoint be reached without authentication? |
| **I** | Input Control | 0–3 | How much attacker-controlled input reaches the handler? |
| **D** | Dangerous Func | 0–3 | Number of dangerous functions (system/popen/exec) on the data path |
| **C** | Dataflow Complexity | 0–3 | Length and complexity of the data flow path |
| **F** | File Write | 0–3 | Is there a file write path to the filesystem? |
| **S** | Shell Injection | 1–4 | Feasibility of command injection |
| **V** | Validation | 0–2 | Input validation strength (lower = weaker) |
| **E** | Exploitability | 0–2 | Exploitation preconditions (lower = easier) |

| Threshold | Score | Label |
|-----------|-------|-------|
| LOW | 0–5 | 🟢 Low priority |
| MEDIUM | 6–10 | 🟡 Worth investigating |
| HIGH | 11–16 | 🟠 High priority |
| CRITICAL | ≥17 | 🔴 Immediate deep-dive |

**Maximum**: 23 points

---

## 📋 Generated Report Structure

| Section | Tag | Content |
|---------|-----|---------|
| 1 | [AUTO] | Safety boundary compliance |
| 2 | [AUTO] | Firmware metadata (vendor, model, HASH, architecture) |
| 3 | [AUTO] | Unpacking results (rootfs, file count, directory structure) |
| 4 | [AUTO] | Hardware & system architecture |
| 5 | [AUTO] | Web service inventory (httpd, cgibin, xmldb, PHP) |
| 6 | [AUTO] | Attack surface summary |
| 7 | [AUTO] | Pre-authentication interfaces |
| 8 | [AUTO] | Dangerous function inventory |
| 9 | [AUTO] | Candidate risk ranking (8-dim table) |
| 10 | [AGENT] | Deep dataflow tracing (Agent-powered) |
| 11 | [AUTO+AGENT] | Emulation validation plan |
| 12 | [AGENT] | Validation results |
| 13 | [AGENT] | False positive analysis |
| 14 | [AGENT] | Remediation recommendations |
| 15 | [AUTO] | Log & screenshot index |
| 16 | [AGENT] | Conclusion & next steps |

---

## 🔒 Safety Boundaries (Mandatory)

| # | Rule | Enforcement |
|---|------|-------------|
| R1 | Only analyze local firmware/rootfs/logs | `validate_local_path()` in all scripts — rejects URLs, network mounts, relative paths |
| R2 | Only QEMU/FirmAE isolated environments for validation | No auto-execution; validation plan generation only |
| R3 | Forbidden: public IPs, real routers, campus network devices | Zero public IP references; RFC 1918 addresses only |
| R4 | Forbidden: reverse shells, persistence, telnet, download+execute | All validation commands use harmless markers only |
| R5 | Verification commands: only `id`, `echo`, `touch /tmp/lab_marker*` | Hardcoded in validation templates |
| R6 | If cannot confirm local emulation, STOP and prompt for human | Scripts exit with clear error messages on failures |
| R7 | Do not fabricate experimental results | Missing data marked `待补充`; no placeholder substitution |
| R8 | Mark incomplete parts as `待完成` | Report template has built-in placeholder mechanism |

---

## 📦 Output Directory Structure

After a full pipeline run:

```
output/
├── 自动生成的漏洞分析报告.md          # ★ Final 16-section report
├── logs/                              # Step-by-step logs
│   ├── 01_collect_firmware_info.log
│   ├── unpack_firmware.log
│   ├── web_entry_scan.log
│   ├── dangerous_pattern_scan.log
│   ├── 05_rank_candidates_*.log
│   └── 06_generate_report_*.log
├── notes/                             # Intermediate analysis notes
│   ├── architecture.txt               #   CPU architecture info
│   ├── web_services.txt               #   Web service inventory
│   ├── web_entry_candidates.md        #   Entry point candidates
│   └── dangerous_pattern_inventory.md #   Danger pattern summary
├── findings/                          # Analysis findings
│   ├── ranked_candidates.md           #   8-dim risk ranking table
│   └── validation_plan.md             #   QEMU/FirmAE validation plan
├── handlers.txt                       # All _main handler functions
├── cgi_files.txt / php_files.txt      # Entry point inventories
├── auth_boundary_results.txt          # Auth boundary matrix
├── dangerous_functions.txt            # Dangerous function inventory
├── preauth_danger_cross.txt           # Preauth × danger cross-ref
└── firmware_info_*.txt                # Firmware metadata
```

---

## 🔧 Handling Failures

### Firmware extraction fails

```bash
# Manual extraction with binwalk
python3 -m binwalk -Me firmware.bin -C ./manual_extract/

# Manual SquashFS extraction
dd if=firmware.bin of=rootfs.squashfs bs=1 skip=<SquashFS_offset>
sasquatch -d ./squashfs-root rootfs.squashfs

# Record existing rootfs path
echo "/path/to/pre-extracted/squashfs-root" > output/notes/rootfs_path.txt
```

### Empty handler list

```bash
# Verify cgibin exists
file rootfs/htdocs/cgibin
# Manual handler extraction
strings rootfs/htdocs/cgibin | grep -E '_main$' | sort -u
```

### Better ranking accuracy

```bash
# Use cgibin-only handlers instead of all ELF binaries
sed -n '/^## \[cgibin\]/,/^## \[/p' output/handlers.txt \
    | grep '_main$' | sed 's/^[[:space:]]*-[[:space:]]*//' \
    > output/cgibin_handlers.txt
python3 scripts/rank_candidates.py -i output/cgibin_handlers.txt \
    -f text -o output --no-json
```

---

## 🧪 Validated Target

| Attribute | Value |
|-----------|-------|
| Device | D-Link DIR-859 |
| Firmware | FW105b03 |
| Architecture | MIPS32 Big Endian, MIPS32 rel2 |
| C Library | uClibc 0.9.33.2 |
| Toolchain | GCC (GNU) 4.3.3, Buildroot |
| File System | SquashFS 4.0 LZMA, 2151 inodes |
| Web Server | httpd (D-Link proprietary) |
| CGI Mode | Multi-call cgibin binary (20 handlers) |
| Known CVE | CVE-2019-17621 — gena.cgi SUBSCRIBE Callback command injection |

### Top Scoring Candidates (cgibin handlers only)

| Rank | Handler | Score | Risk | Preauth |
|------|---------|-------|------|---------|
| 1 | genacgi_main | 20/23 | 🔴 CRITICAL | Yes |
| 2 | hnap_main | 19/23 | 🔴 CRITICAL | Partial |
| 3 | soapcgi_main | 19/23 | 🔴 CRITICAL | Yes |
| 4 | ssdpcgi_main | 19/23 | 🔴 CRITICAL | Yes |

---

## 📐 Supported Firmware Formats

| Format | Magic | Support | Notes |
|--------|-------|---------|-------|
| DLOB (D-Link) | `signature=wrgac37_dlink...` | ✅ Full | Header recognition + offset calculation |
| uImage (U-Boot) | `27051956` | ✅ Full | Magic recognition |
| SquashFS 3.0/4.0 (standard) | `hsqs` | ✅ Full | unsquashfs direct extraction |
| SquashFS 4.0 LZMA (non-standard) | `hsqs` + lzma | ⚠️ Needs sasquatch | 3rd-party tool dependency |
| TRX (Broadcom) | `HDR0` | ✅ Recognition | Magic matching |
| CPIO / ZIP / GZIP | varies | ✅ Recognition | Delegated to standard tools |
| Encrypted firmware | N/A | ❌ Not supported | Requires manual decryption first |

---

## 🔮 Roadmap

| Priority | Item | Description |
|----------|------|-------------|
| P0 | Precise scoring integration | Auto-read `auth_boundary_results.txt` + `dangerous_functions.txt` for evidence-level scores |
| P0 | Agent auto-completion | Claude Code Agent fills [AGENT] report sections automatically |
| P1 | Multi-architecture support | ARM/PPC/x86 ELF security checks + corresponding QEMU binaries |
| P1 | Ghidra/angr integration | Headless decompilation + symbolic execution for dataflow tracing |
| P1 | workflow_state.json | Checkpoint/resume with input→output hash tracking |
| P2 | HTML interactive reports | Heatmaps, dataflow topology graphs, collapsible sections |
| P2 | Dockerization | All dependencies in a single container |
| P3 | Multi-firmware diff | Cross-version vulnerability/patch identification |

---

## ⚖️ License & Disclaimer

This tool is for **educational, research, and authorized security audit purposes only**.

- ✅ Local firmware analysis in an isolated lab environment
- ✅ Authorized penetration testing with written consent
- ❌ Unauthorized testing of devices you do not own
- ❌ Any use against real production devices or public IPs
- ❌ Generation or distribution of malicious software

The authors assume no liability for misuse. By using this tool, you agree to comply with all applicable laws and regulations.

---

## 📄 References

- CVE-2019-17621: [NVD Detail](https://nvd.nist.gov/vuln/detail/CVE-2019-17621)
- Binwalk: [ReFirmLabs/binwalk](https://github.com/ReFirmLabs/binwalk)
- sasquatch: [devttys0/sasquatch](https://github.com/devttys0/sasquatch)
- FirmAE: [pr0v3rbs/FirmAE](https://github.com/pr0v3rbs/FirmAE)
