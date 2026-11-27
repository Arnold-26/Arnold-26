<p align="center">
  <a href="https://github.com/Arnold-26">
    <img src="https://capsule-render.vercel.app/api?type=transparent&fontColor=2ea043&fontSize=54&height=90&width=890&text=Hello!%20I'm%200ffby0ne" alt="Hello! I'm 0ffby0ne" />
  </a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Caveat&weight=600&size=26&pause=1000&color=a371f7&center=true&vCenter=true&width=900&height=44&lines=Binary%20Exploitation%20%E2%80%A2%20Reverse%20Engineering%20%E2%80%A2%20CTF;glibc%20internals%2C%20heap%20grooming%2C%20FSOP;I%20break%20binaries%2C%20then%20I%20write%20down%20why%20they%20broke" alt="Typing headlines" />
</p>

### 🧭 Who I am

CTF player. I spend my time inside binaries: reading them, breaking them, and writing down the exact moment a program loses control of its own memory.

I care less about the flag than about the *why*. A working exploit is a proof, not an explanation, so I keep the reasoning, the failed attempts and the code in the same place.

### 🎯 What I actually work on

| Domain | What I did |
|---|---|
| **Binary exploitation** | fastbin dup and arbitrary free, unsorted bin attack over `global_max_fast`, FSOP through `_IO_list_all` on glibc 2.23, House of Orange plus House of Apple 2 on 2.35, format string leaks, ret2dlresolve, BPF programs |
| **Reverse engineering** | a custom Verilog CPU ISA recovered from its wasm build, VM bytecode, packed PE, hand written disassembly |
| **Cryptography** | differential cryptanalysis on a Feistel-like construction (Furman delta), MT19937 state recovery with z3, weak Diffie-Hellman, RSA oracles, affine AES |
| **Web and protocol** | CSRF chained with window-name reuse, S/MIME boundary confusion, CRLF injection in mail headers, JWT and session flaws |
| **Forensics** | macro documents, PCAP reconstruction, registry hives, disk images, stego on raw pixels |

### 🏅 Four that cost me the most

- **sice_cream** (glibc 2.23) : no `free()` in the binary, so the whole chain runs on `malloc` alone. House of Orange to leak libc, then `global_max_fast` pushed to the maximum, then a forged `_IO_FILE` in `_IO_list_all` and a one-gadget at `exit()`.
- **solfire** (eBPF, Solana) : the ledger index is bounded at `0x280` inclusive, so the read lands one step past the account padding. The runtime maps every input as a single `MM_INPUT` region, so the read does not fault, and the vault pays.
- **Clouds** (crypto) : a differential attack where the difference survives the multiplication with `a + a' = 2^63 - 2`, plus a degenerate first round recovered with two plaintexts apart from `2^63`.
- **secure-email-service** (S/MIME) : the server and the parser disagree on where the inner multipart ends. Predicting the two MT19937 draws that become the boundaries is what makes the mail parseable in two different ways.

### 🛠️ Toolbox

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

<p align="left">
  <img src="https://img.shields.io/badge/pwntools-1F1F1F?style=for-the-badge" alt="pwntools" />
  <img src="https://img.shields.io/badge/GDB%20%2B%20pwndbg-8B0000?style=for-the-badge" alt="GDB" />
  <img src="https://img.shields.io/badge/Ghidra-FF7A00?style=for-the-badge" alt="Ghidra" />
  <img src="https://img.shields.io/badge/z3-2E2E2E?style=for-the-badge" alt="z3" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/Clang%20BPF-1F1F1F?style=for-the-badge&logo=llvm&logoColor=white" alt="Clang BPF" />
</p>

### 📌 The logbook

<p align="center">
  <a href="https://github.com/Arnold-26/cylab-academy-writeups">
    <img src="https://github-readme-stats-five-sigma-99.vercel.app/api/pin/?username=Arnold-26&repo=cylab-academy-writeups&theme=tokyonight&title_color=2ea043&icon_color=2ea043&hide_border=true&bg_color=00000000" alt="cylab-academy-writeups" />
  </a>
</p>

`cylab-academy-writeups` : 521 of 525 CyLab Academy challenges, one writeup each, and 163 solve scripts next to them. Every entry keeps the statement, the reasoning, the method that worked and the dead ends that did not. Pull requests welcome for the four I could not finish.

### 🔗 Connect With Me

<p align="left">
  <a href="https://github.com/Arnold-26" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/arnold-gbedey-01b32a246" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:arnoldgbedey900@gmail.com" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

### 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats-five-sigma-99.vercel.app/api?username=Arnold-26&show_icons=true&theme=tokyonight&title_color=2ea043&icon_color=2ea043&hide_border=true&bg_color=00000000&count_private=true" alt="stats" />
  <img height="165" src="https://github-readme-stats-five-sigma-99.vercel.app/api/top-langs/?username=Arnold-26&layout=compact&theme=tokyonight&title_color=2ea043&icon_color=2ea043&hide_border=true&bg_color=00000000&langs_count=8" alt="top langs" />
</p>

### 📈 Contribution Graph

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Arnold-26&bg_color=00000000&color=2ea043&line=2ea043&point=c9d1d9&area=true&hide_border=true" alt="activity graph" />
</p>

---
<p align="center"><i>⭐️ From <a href="https://github.com/Arnold-26">0ffby0ne</a></i></p>
