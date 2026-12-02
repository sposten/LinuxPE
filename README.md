# LinuxPE — The "Pro Enough" New User's Guide to Linux

A friendly, practical, zero-gatekeeping introduction to Linux built for students and new software engineers.

## Files in This Repository

- **[`pro-enough-linux-guide.md`](pro-enough-linux-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-linux-guide.html`](pro-enough-linux-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-linux-guide.pdf`](pro-enough-linux-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — Why Linux exists (90-second Unix/GNU/Linux history), distros (Omarchy included), Live USBs (read-only vs. persistent sticks, and making one with Rufus), CLI vs. GUI, `sudo` & passwords, the filesystem from `/` out, file navigation/search/deletion plus built-in help (`--help`, `man`, `tldr`), Networking 101 (IPs, NAT, DHCP reservations, hostnames), and FTP → SSH.
2. **Part 2: Two Big Concepts First** — Shells (Bash, plus why people pick Zsh or Fish); VMs vs. Containers vs. Kubernetes with real-world examples, and QEMU/KVM, Linux's built-in VM engine.
3. **Part 3: Leveling Up** — 15 more essentials. Sections 11–17 are the everyday toolbelt (permissions tables, `apt`/`dnf`/`pacman`, pipes, `&&` and escaping, processes, aliases and `~/.bashrc`, `nano`/`vim` and why veterans love `vi`, SSH keys). Sections 18–25 are "Running a Real Server": one web-server scenario where `tmux`, `systemctl`/`journalctl`, `ss`/`curl`/`ufw`, `df`/`du`/`free`, a `tar` backup script, `cron` and symlink releases work together, ending with a symptom → command table.
4. **Part 4: The Engineer's Toolkit** — Ollama (how to browse and choose models, plus a hardware/VRAM sizing guide), Wireshark & `tcpdump`, modern CLI add-ins (`ripgrep`, `fd`, `fzf`, `bat`, `btop`, `Tailscale`, `uv`/`mise`), `grep`/`awk`/`sed`, and Modern Text Editors vs. Word Processors (LibreOffice, WordCraft, Markdown, LaTeX/Typst).
5. **Part 5: Real-World Survival** — App formats (`Flatpak` & Flathub, `AppImage`, `.deb`, `.rpm`, `Snap`), commercial software & gaming (Steam/Proton, Wine/Bottles & community debate), NVIDIA/dual-booting, `Timeshift` snapshots, a First-10-Minutes dev checklist for Ubuntu, Fedora and Arch, and a 5-step troubleshooting playbook.
6. **Appendix A:** The "Pro Enough" CLI Cheat Sheet, grouped by job (help, files, text, chaining, permissions, packages, processes, networking, services, archives, local AI, shortcuts).
7. **Appendix B:** Generous A–Z Glossary of Technical Terms.
8. **Appendix C:** Where to Learn More (O'Reilly & No Starch books, Hacker News, Techmeme, top Linux/engineering YouTubers, and interactive labs).

## Read It Online

The latest edition is published free at **[proenough.com/library/pro-enough-linux-guide](https://proenough.com/library/pro-enough-linux-guide/)**.

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
