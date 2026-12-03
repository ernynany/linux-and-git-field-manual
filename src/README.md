# Linux Engineering & Certification Field Manual

Everything needed to pass **LFCS**, **RHCSA (EX200)** and **RHCE (EX294)**, and to run Linux at work: concepts explained first, then every command for that area, with the Debian/Ubuntu and Red Hat/RHEL form of each given side by side wherever they differ.

## How this book is organised

The manual is thirteen chapters in five parts. Each chapter opens with its concepts and vocabulary, then the commands that act on them, then the traps that cost marks in the exam and cause outages at work.

| Part | Chapters |
| --- | --- |
| Getting started | 1. Start here |
| Foundations | 2. Essential commands · 3. Text processing · 4. Automation |
| System administration | 5. Users & groups · 6. Boot & systemd · 7. Software · 8. Storage · 9. Networking · 10. Security |
| Beyond the basics | 11. Containers & VMs · 12. Performance |
| Exam preparation | 13. Exam drills |

Studying for LFCS by domain rather than by chapter? The [LFCS objective map](01-start-here/lfcs-objective-map.md) lists every objective in the current blueprint with links to the sections that cover it.

## How every command block is written

When the two distribution families differ, a comment names the family:

```bash
# Debian / Ubuntu
sudo apt install -y nginx

# RHEL / Rocky / Alma / Fedora
sudo dnf install -y nginx
```

No family comment means the command is identical on both. `<angle brackets>` mark a value you substitute, and `sudo` is written out wherever root is required.

## Finding your way around

- **Sidebar** — the chapters and their sections. The ☰ button hides it.
- **Search** — press `S` or `/` anywhere, or use the 🔍 button.
- **Next and previous** — the arrow keys, or the chevrons at the sides of the page.
- **Theme** — the 🖌 button switches between light and dark themes.
- **Print or PDF** — the 🖨 button opens the whole book as one page, ready to print or save as PDF.

## Where to start

- **New to Linux:** read chapters 2 to 6 in order. They cover roughly 60% of everything that follows.
- **LFCS:** one chapter every two days, then [Exam drills](13-exam-drills/index.md) twice — once reading, once with your hands on a terminal and the book closed.
- **RHCSA:** everything except the Ansible half of Automation, with Security read in full.
- **RHCE:** Automation is the exam. Read it alongside Performance and the service sections of Networking.
- **A problem at work right now:** go straight to the chapter, then to its troubleshooting section. Every chapter ends with one.
