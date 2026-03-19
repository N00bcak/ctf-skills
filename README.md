# ctf-skills

Codex-compatible skills for solving CTF challenges: web exploitation, binary pwn, crypto, reverse engineering, forensics, OSINT, malware analysis, and cross-category orchestration.

Each top-level directory is a standalone skill with a `SKILL.md`, Codex UI metadata, and supporting reference material. Keep the directories intact so the linked markdown references remain adjacent to each skill.

## Skills

| Skill | Files | Description |
|-------|-------|-------------|
| **ctf-web** | 9 | SQLi (EXIF metadata injection), XSS, SSTI, SSRF (Host header, DNS rebinding), JWT (JWK/JKU/KID injection), prototype pollution, file upload RCE, Node.js VM escape, XXE, JSFuck, Web3/Solidity, delegatecall abuse, transient storage clearing collision, Groth16 proof forgery, phantom market unresolve, HAProxy bypass, polyglot XSS, CVEs, HTTP TRACE bypass, LLM jailbreak, Tor fuzzing, SSRF→Docker API RCE, PHP type juggling, PHP LFI / php://filter, DOM XSS jQuery hashchange, XML entity WAF bypass, React Server Components Flight RCE (CVE-2025-55182), XS-Leak timing oracle, GraphQL CSRF, Unicode case folding XSS (long-s U+017F), CSS font glyph container query exfiltration, Hyperscript CDN CSP bypass, PBKDF2 prefix timing oracle, SSTI `__dict__.update()` quote bypass, ERB SSTI Sequel bypass, affine cipher OTP brute-force, Express.js `%2F` middleware bypass, IDOR on WIP endpoints, Apache mod_status info disclosure + session forging, OAuth/OIDC exploitation, CORS misconfiguration, Thymeleaf SpEL SSTI + Spring FileCopyUtils WAF bypass, Castor XML xsi:type JNDI, Apache ErrorDocument expression file read, SAML XPath digest smuggling (CVE-2024-45409), PaperCut auth bypass (CVE-2023-27350), Zabbix SQLi (CVE-2024-22120), CI/CD variable theft, git history credential leak, identity provider API takeover, Guacamole connection extraction, login page poisoning, TeamCity REST API RCE, Squid proxy pivoting, LaTeX injection RCE, Java deserialization (ysoserial), Python pickle RCE, race conditions (TOCTOU), client-side HMAC bypass via leaked JS secret, SQLite file path traversal string equality bypass |
| **ctf-pwn** | 11 | Buffer overflow, ROP chains, ret2csu, ret2vdso, bad char XOR bypass, exotic gadgets (BEXTR/XLAT/STOSB/PEXT), stack pivot (xchg rax,esp, double leave;ret to BSS), SROP with UTF-8 constraints, format string, heap exploitation (unlink, House of Apple 2, Einherjar, signed/unsigned char underflow, tcache pointer decryption, unsorted bin promotion, XOR keystream brute-force write, application-level heap grooming), FSOP (stdout TLS leak, TLS destructor `__call_tls_dtors` hijack, leakless libc via multi-fgets stdout overwrite), RETF x64→x32 architecture switch seccomp bypass, GC null-ref cascading corruption, stride-based OOB leak, canary byte-by-byte brute force, seccomp bypass, sandbox escape, custom VMs, VM UAF slab reuse, io_uring UAF SQE injection, integer truncation int32→int16, musl libc heap (meta pointer + atexit), custom shadow stack pointer overflow bypass, signed int overflow negative OOB heap write, XSS-to-binary pwn bridge, Linux kernel exploitation (ret2usr, kernel ROP prepare_kernel_cred/commit_creds, modprobe_path, core_pattern, tty_struct kROP, userfaultfd race, SLUB heap spray, KPTI trampoline/signal handler bypass, KASLR/FGKASLR __ksymtab bypass, SMEP/SMAP, GDB module debugging, initramfs/virtio-9p workflow, MADV_DONTNEED race window extension, cross-cache CPU-split attack, PTE overlap file write), Windows SEH overwrite + pushad VirtualAlloc ROP, IAT-relative resolution, detached process shell stability, SeDebugPrivilege SYSTEM escalation |
| **ctf-crypto** | 9 | RSA (small e, common modulus, Wiener, Fermat, Pollard p-1, Hastad broadcast, Coppersmith, Manger, Manger OAEP timing, p=q bypass, cube root CRT, phi multiple factoring), AES, ECC (Ed25519 torsion side channel), ECDSA nonce reuse, PRNG (MT float recovery via GF(2) matrix for token prediction, V8 XorShift128+ Math.random state recovery, C srand/rand ctypes synchronization), ZKP, Groth16 broken setup, DV-SNARG forgery, KZG pairing oracle permutation recovery, braid group DH, LWE/CVP lattice attacks, AES-GCM, classic/modern ciphers, Kasiski examination, multi-byte XOR frequency analysis, S-box collision, GF(2) CRT, historical ciphers, OTP key reuse, logistic map PRNG, RsaCtfTool, tropical semiring residuation, LFSR stream cipher attacks (Berlekamp-Massey, correlation attack) |
| **ctf-reverse** | 7 | Binary analysis, custom VMs, WASM, RISC-V, Rust serde, Python bytecode, OPAL, UEFI, game clients, anti-debug, pwntools binary patching, Binary Ninja, dogbolt.org, Frida dynamic instrumentation, angr symbolic execution, lldb, x64dbg, Sprague-Grundy game theory, kernel module maze solving, multi-threaded VM channels, multi-layer self-decrypting brute-force, convergence bitmap, .NET/Android RE (RijndaelManaged XOR+AES two-stage decode), Flutter/Dart AOT (Blutter), Verilog/hardware RE, Godot/Roblox game assets, CVP/LLL lattice validation, JNI RegisterNatives, decision tree obfuscation, GLSL shader VM, GF(2^8) Gaussian elimination, Z3 single-line Python circuit, sliding window popcount, Ruby/Perl polyglot, Electron ASAR + native binary reversing, Node.js npm runtime introspection, Go binary reversing (GoReSym, goroutines), Rust binary reversing (demangling, panic strings), multi-thread anti-debug decoy + signal handler MBA, backdoored shared library detection |
| **ctf-forensics** | 9 | Disk/memory forensics, RAID 5 XOR recovery, APFS snapshot recovery, Windows KAPE triage, Windows/Linux forensics, steganography, network captures, tcpdump, TLS/SSL keylog decryption, USB HID drawing, UART decode, side-channel power analysis, packet timing, 3D printing, signals/hardware (VGA, HDMI, DisplayPort), BMP bitplane QR, image puzzle reassembly, audio FFT notes, KeePass v4 cracking, cross-channel multi-bit LSB, F5 JPEG DCT detection, PNG palette stego, keyboard acoustic side-channel, TCP flag covert channel, Brotli decompression bomb seam, Git reflog/fsck squash recovery, browser artifact analysis, DNS trailing byte binary encoding, fake TLS stream with mDNS key and printability merge, seed-based pixel permutation stego, SMB RID recycling via LSARPC, Timeroasting MS-SNTP hash extraction, Android forensics, Docker container forensics, cloud storage forensics |
| **ctf-osint** | 3 | Social media, geolocation, Google Lens cropped region search, reflected/mirrored text reading, Street View panorama matching, What3Words micro-landmark matching, Google Plus Codes, Baidu reverse image search, Overpass Turbo spatial queries, username enumeration, username metadata mining (postal codes), Strava fitness route OSINT, Google Maps photo verification, DNS recon, archive research, Google dorking (TBS image filters), Telegram bots, FEC filings, WHOIS investigation |
| **ctf-malware** | 3 | Obfuscated scripts, C2 traffic, custom crypto protocols, .NET malware, PyInstaller unpacking, PE analysis, sandbox evasion, anti-analysis (VM detection, timing evasion, API hashing, process injection), dynamic analysis (strace/ltrace, network monitoring, memory extraction), YARA rules, shellcode analysis, memory forensics (Volatility malfind, process injection) |
| **ctf-misc** | 8 | Pyjails, bash jails, encodings, RF/SDR, DNS exploitation, Unicode stego, floating-point tricks, game theory, commitment schemes, WASM, K8s, custom assembly sandbox escape, ML weight perturbation negation, cookie checkpoint, Flask cookie leakage, WebSocket game manipulation, Whitespace esolang, Docker group privesc, LoRA adapter weight merging, De Bruijn sequence, Brainfuck instrumentation, WASM linear memory manipulation, quine context detection, repunit decomposition, indexed directory QR reassembly, multi-stage URL encoding chains, neural network encoder collision, sudo wildcard fnmatch injection, crafted pcap sudoers.d, monit process injection, Apache -d override, backup cronjob SUID, PostgreSQL COPY TO PROGRAM, PostgreSQL backup credential extraction, NFS share exploitation, SSH Unix socket tunneling, PaperCut Print Deploy privesc, Squid proxy pivoting, Zabbix admin password reset, WinSSHTerm credential decryption |
| **solve-challenge** | 0 | Orchestrator skill — analyzes challenge and delegates to category skills |

## Recommended Codex Workflow

- Use a category skill directly when the evidence clearly points to one domain.
- Use `solve-challenge` when the challenge is unknown at the start or clearly spans multiple categories.
- Start from the real artifacts: source code, binaries, packets, dumps, requests, responses, metadata, and packaging.
- Prefer shell-first and source-first analysis over remembered patterns or challenge summaries.
- Keep the first pass narrow. Widen to a second skill only when the evidence shows a concrete cross-category link.
- Keep an exhaustive ledger of plausible weaknesses and validate the simplest PoCs first before committing to the most complex path.

## Apple Silicon Workflow

- On Apple Silicon macOS, identify binary format and architecture early with `file`, `otool`, `lipo`, headers, and related tooling.
- For x86 or Linux ELF targets, prefer IDA-first static analysis before attempting execution.
- If the agent is on macOS, inspect `~/Documents/qemu` for existing VM images and snapshots before creating new ones.
- Use QEMU-based execution when runtime behavior is necessary:
  - `qemu-user` for simple foreign Linux userland targets
  - fuller virtualized environments when libc, kernel, or environment fidelity matters
  - `virtme-ng` for kernel and VM-oriented Linux testing when available
- Keep QEMU sessions headless and interact through serial, SSH, monitor sockets, or other non-GUI channels.
- Treat Rosetta as unrelated to Linux ELF execution.

## Recommended MCP Stack

- Mandatory: [IDA Pro MCP](https://github.com/mrexodia/ida-pro-mcp)
- Optional debugger support: [MCP Server GDB](https://github.com/pansila/mcp_server_gdb)
- Optional web support:
  - [Playwright MCP](https://github.com/microsoft/playwright-mcp)
  - [PortSwigger Burp MCP Server](https://github.com/PortSwigger/mcp-server)
- Optional forensics and malware support:
  - [Wireshark MCP](https://github.com/sarthaksiddha/wireshark-mcp)
  - [Volatility MCP Server](https://github.com/bornpresident/Volatility-MCP-Server)

Scan for available MCP servers at the start of a solve, but do not block on them. Fall back immediately to shell tooling and direct artifact inspection if the relevant MCP is not present.

## License

MIT
