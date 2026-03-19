---
name: solve-challenge
description: Orchestrates category-specific CTF skills for unknown or mixed-category challenges. Use when given a challenge bundle, file set, binary, web target, network endpoint, or service and the primary category is not yet confirmed or likely spans multiple domains.
---

# CTF Challenge Solver

Use this skill as an explicit orchestrator for unknown or mixed-category challenges. Start from the real artifacts, choose the narrowest skill that fits the evidence, and widen only when the evidence forces it.

## Workflow

### Step 0: Inventory the Real Challenge Surface

1. **List the real artifacts** -- files, archives, URLs, prompts, binaries, containers, PCAPs, images, audio, memory dumps, and service endpoints.
2. **Identify the execution surface** -- use `file`, `strings`, `xxd`, `binwalk`, `otool`, `lipo`, and headers to classify binary format, packaging, architecture, and likely runtime needs.
3. **Inventory available MCP servers** -- prefer the MCP that matches the artifact: IDA Pro MCP for binaries, browser tooling for web, packet or memory tooling for forensics and malware.
4. **Check the host OS early** -- if the agent is on macOS, assume foreign binaries may need IDA-first static analysis and QEMU-backed execution rather than native runtime.
5. **Reuse existing VM assets first** -- on macOS, inspect `~/Documents/qemu` for existing images, snapshots, or machine directories before creating anything new.
6. **Keep emulation headless** -- when QEMU is needed, prefer headless mode and interact through serial, SSH, monitor sockets, or other non-GUI channels.

### Step 1: Choose an Operating Mode

- **Single-category mode:** Use this when artifact type, service behavior, and challenge text all align on one domain and there is no conflicting signal.
- **Hybrid mode:** Use this when the bundle already spans multiple domains or the first pass exposes a second concrete domain.
- **Pivot rule:** Break out of the initial skill only on evidence or after that skill's quick wins plus one focused deeper pass are exhausted.

### Step 2: Recon

1. **Explore files** -- List the challenge directory, run `file *` on everything
2. **Triage binaries and packages** -- `strings`, `xxd | head`, `binwalk`, `checksec`, `otool`, `lipo`, and format-specific tooling
3. **Fetch links** -- If the challenge mentions URLs, fetch them FIRST for context
4. **Connect** -- Try remote services (`nc`) to understand what they expect
5. **Read the true implementation** -- Source code, templates, scripts, disassembly, packet contents, and metadata outrank hints and writeups
6. **Read hints** -- Challenge descriptions, filenames, and comments often contain clues, but they are not the source of truth

### Step 3: Categorize

Determine the primary category from the real evidence, then use the matching skill name as the first focused working set.

**By file type:**
- `.pcap`, `.pcapng`, `.evtx`, `.raw`, `.dd`, `.E01` -> forensics
- `.elf`, `.exe`, `.so`, `.dll`, binary with no extension -> reverse or pwn (check if remote service provided -- if yes, likely pwn)
- `.py`, `.sage`, `.txt` with numbers -> crypto
- `.apk`, `.wasm`, `.pyc` -> reverse
- Web URL or source code with HTML/JS/PHP/templates -> web
- Images, audio, PDFs with no obvious content -> forensics (steganography)

**By challenge description keywords:**
- "buffer overflow", "ROP", "shellcode", "libc", "heap" -> pwn
- "RSA", "AES", "cipher", "encrypt", "prime", "modulus", "lattice", "LWE", "GCM" -> crypto
- "XSS", "SQL", "injection", "cookie", "JWT", "SSRF" -> web
- "disk image", "memory dump", "packet capture", "registry", "power trace", "side-channel", "spectrogram", "audio tracks", "MKV" -> forensics
- "find", "locate", "identify", "who", "where" -> osint
- "obfuscated", "packed", "C2", "malware", "beacon" -> malware
- "jail", "sandbox", "escape", "encoding", "signal", "game", "Nim", "commitment", "Gray code" -> misc

**By service behavior:**
- Port with interactive prompt, crash on long input -> pwn
- HTTP service -> web
- netcat with math/crypto puzzles -> crypto
- netcat with restricted shell or eval -> misc (jail)

### Step 4: Select a Primary Skill Focus

Once you identify the category, use the matching skill as the first narrow working set:

| Category | Skill | When to Use |
|----------|-------|-------------|
| Web | `ctf-web` | XSS, SQLi, SSTI, SSRF, JWT, file uploads, prototype pollution |
| Pwn | `ctf-pwn` | Buffer overflow, format string, heap, ROP, sandbox escape |
| Crypto | `ctf-crypto` | RSA, AES, ECC, PRNG, ZKP, classical ciphers |
| Reverse | `ctf-reverse` | Binary analysis, game clients, VMs, obfuscated code |
| Forensics | `ctf-forensics` | Disk images, memory dumps, event logs, stego, network captures |
| OSINT | `ctf-osint` | Social media, geolocation, DNS, public records |
| Malware | `ctf-malware` | Obfuscated scripts, C2 traffic, PE/.NET analysis |
| Misc | `ctf-misc` | Jails, encodings, RF/SDR, esoteric languages, constraint solving |

Keep the first pass narrow. If later evidence shows a second domain, widen deliberately instead of mixing every category at once.

### Step 5: Keep an Exhaustive Vulnerability Ledger

- Maintain a running list of every plausible weakness, bug class, bypass, or attack path suggested by the evidence.
- Prefer the simplest confirming PoCs first so you can quickly prove or kill hypotheses without overcommitting to one idea.
- Do not stop after finding one likely issue if other simple, testable weaknesses are still unverified.
- Revisit and expand the list whenever new source, packets, binaries, or responses reveal new surface area.

### Step 6: Pivot on Evidence, Not Habit

If your first approach doesn't work:

1. **Re-examine assumptions** -- Is this really the category you think? A "web" challenge might need crypto for JWT forgery. A "forensics" PCAP might contain a pwn exploit to replay.
2. **Try a second skill only with evidence** -- Many challenges span multiple categories, but only widen after you can point to the cross-cutting artifact or behavior.
3. **Look for what you missed** -- Hidden files, alternate ports, response headers, comments in source, metadata in images.
4. **Simplify** -- If an exploit is too complex, check if there's a simpler path (default creds, known CVE, logic bug).
5. **Check edge cases** -- Off-by-one, race conditions, integer overflow, encoding mismatches.

**Common multi-category patterns:**
- Forensics + Crypto: encrypted data in PCAP/disk image, need crypto to decrypt
- Web + Reverse: WASM or obfuscated JS in web challenge
- Web + Crypto: JWT forgery, custom MAC/signature schemes
- Reverse + Pwn: reverse the binary first, then exploit the vulnerability
- Forensics + OSINT: recover data from dump, then trace it via public sources
- Misc + Crypto: jail escape requires building crypto primitives under constraints
- OSINT + Stego: social media posts with unicode homoglyph steganography (Cyrillic lookalikes encode bits)
- Web + Forensics: paywall bypass (curl reveals content hidden by CSS overlays)
- Misc + Crypto + Game Theory: multi-phase interactive challenges with AES decryption → HMAC commitment → combinatorial game solving (GF(256) Nim)
- Crypto + Geometry + Lattice: multi-layer challenges progressing from spatial reconstruction → subspace recovery → LWE solving → AES-GCM decryption
- Forensics + Signal Processing: power traces / side-channel analysis requiring statistical analysis of measurement data
- Forensics + Network + Encoding: timing-based encoding in PCAP (inter-packet intervals encode binary data)

## Apple Silicon Notes

- Identify binary format and architecture early: Mach-O vs ELF vs PE, plus x86, x86-64, arm64, or uncommon targets.
- For x86 or Linux ELF targets on Apple Silicon, prefer IDA Pro MCP and static analysis first.
- If the host is macOS, check `~/Documents/qemu` before creating new VM assets and prefer reusing existing images or snapshots.
- Use `qemu-user` for simple foreign Linux userland execution and fuller virtualized environments when libc, kernel, or environment fidelity matters.
- Keep QEMU sessions headless and interact through serial, SSH, monitor sockets, or other non-GUI channels.
- `virtme-ng` is a strong QEMU-backed option for kernel and VM-oriented Linux testing when available.
- Rosetta is not a solution for Linux ELF work. If faithful runtime is unavailable, continue statically or with emulator-backed validation instead of stalling.

## Flag Formats

Flags vary by CTF. Common formats:
- `flag{...}`, `FLAG{...}`, `CTF{...}`, `TEAM{...}`
- Custom prefixes: check the challenge description or CTF rules for the format (e.g., `ENO{...}`, `HTB{...}`, `picoCTF{...}`)
- Sometimes just a plaintext string with no wrapper

**Validation rule (important):**
- If you find multiple flag-like strings, treat them as candidates and validate before finalizing.
- Prefer the token tied to the intended artifact/workflow (not random metadata noise or obvious decoys).
- Do a corpus-wide uniqueness check and include the source file/path when reporting.

```bash
# Search for common flag patterns in files
grep -rniE '(flag|ctf|eno|htb|pico)\{' .
# Search in binary/memory output
strings output.bin | grep -iE '\{.*\}'
```

## Quick Reference

```bash
# Recon
file *                                    # Identify file types
strings binary | grep -i flag             # Quick string search
xxd binary | head -20                     # Hex dump header
binwalk -e firmware.bin                   # Extract embedded files
checksec --file=binary                    # Check binary protections

# Connect
nc host port                              # Connect to challenge
echo -e "answer1\nanswer2" | nc host port # Scripted input
curl -v http://host:port/                 # HTTP recon

# Python exploit template
python3 -c "
from pwn import *
r = remote('host', port)
r.interactive()
"
```
