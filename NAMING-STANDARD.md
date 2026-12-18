\# The Kilby Project — Naming \& Filesystem Standard



\## 1. Purpose

This standard defines how boards, modules, files, and directories are named across \*\*The Kilby Project\*\* (an educational modular computer platform honoring Jack Kilby, inventor of the integrated circuit). 



Enforcing a strict, POSIX-portable naming convention ensures seamless compatibility across Linux, macOS, and Windows filesystems, prevents shell-escaping errors in `kicad-cli` and build scripts, and maintains clean URLs on GitHub.



\---



\## 2. Two-Tier Naming Architecture

Every hardware artifact has two paired representations:

1\. \*\*Display Name (Human-Readable):\*\* Used on PCB silkscreens, schematic title blocks, and Markdown documentation headings.

2\. \*\*Machine Slug (Filesystem \& Git):\*\* Used for directories, KiCad project files, Gerber archives, and repository tags.



\### Format Pattern

\* \*\*Display Name:\*\* `Kilby <Role>-<Variant>` (e.g., `Kilby Core-Z`)

\* \*\*Machine Slug:\*\* `kilby-<role>-<variant>` (e.g., `kilby-core-z`)



\### Core Role Identifiers

To keep the overall platform CPU-agnostic, the processor architecture is isolated to the `<Variant>` suffix of the main controller board:



| Role | Display Prefix | Machine Prefix | Description |

| :--- | :--- | :--- | :--- |

| \*\*Controller / SBC\*\* | `Kilby Core-` | `kilby-core-` | Standalone single-board computer \& bus master (e.g., `Core-Z` for Z80, `Core-68k` for 68000). |

| \*\*System Expansion\*\* | `Kilby Sys-` | `kilby-sys-` | Multi-function OS enablement cards providing memory management, timers, RTC, and storage (e.g., `Sys-OS`). |

| \*\*Backplane\*\* | `Kilby Backplane-` | `kilby-backplane-` | Passive interconnect bus backplane, suffixed by slot count (e.g., `Backplane-6`). |

| \*\*Peripheral Card\*\* | `Kilby IO-` / `Kilby Mem-` | `kilby-io-` / `kilby-mem-` | Dedicated single-function peripheral, memory, or storage cards plugged into the backplane. |

| \*\*Utility / Debug\*\* | `Kilby Bus-` | `kilby-bus-` | Diagnostic, power, or bus-monitoring cards (e.g., `Bus-Mon`). |



\---



\## 3. Strict Filesystem Rules

All directories, KiCad files, scripts, and release artifacts \*\*must\*\* obey the following constraints:



1\. \*\*Lowercase Only (`a-z`):\*\* Prevents case-sensitivity collisions between Linux (case-sensitive) and Windows/macOS (case-insensitive).

2\. \*\*Hyphens as Separators (`-`):\*\* Never use spaces (` `). Hyphens require no shell quoting and parse cleanly in URLs and CLI arguments.

3\. \*\*Alphanumeric + Hyphens Only (`\[a-z0-9-]`):\*\* Never use parentheses `()`, exclamation marks `!`, ampersands `\&`, `#`, `+`, or slashes `/`. 

&#x20;  \* \*Correct:\* `kilby-io-parallel`

&#x20;  \* \*Incorrect:\* `Kilby I/O (Parallel)!`

4\. \*\*Identical Project Base Names:\*\* Inside any board folder, the directory name and the core KiCad project files must share the exact same base slug.

5\. \*\*Explicit Semantic Revisions:\*\* Append `-v<major>-<minor>` or `-r<rev>` to fabrication exports and schematic PDFs rather than subjective labels like `final` or `new`.



\---



\## 4. Planned \& Standard Board Mapping



| Artifact | Silkscreen / Title Block | Directory \& KiCad Base Name | Fabrication Archive Example |

| :--- | :--- | :--- | :--- |

| \*\*Z80 Main SBC\*\* | `Kilby Core-Z` | `kilby-core-z` | `kilby-core-z-v1-0-gerbers.zip` |

| \*\*6-Slot Backplane\*\* | `Kilby Backplane-6` | `kilby-backplane-6` | `kilby-backplane-6-v1-0-gerbers.zip` |

| \*\*OS Companion Card\*\* | `Kilby Sys-OS` | `kilby-sys-os` | `kilby-sys-os-v1-0-gerbers.zip` |

| \*\*Bus Monitor Card\*\* | `Kilby Bus-Mon` | `kilby-bus-mon` | `kilby-bus-mon-v1-0-gerbers.zip` |



\---



\## 5. Reference Directory Structure

Every hardware board in the repository must follow this layout:



```text

kilby/

├── LICENSE

├── README.md

├── docs/

│   ├── naming-standard.md

│   └── design-decisions.md

└── hardware/

&#x20;   ├── kilby-core-z/

&#x20;   │   ├── kilby-core-z.kicad\_pro

&#x20;   │   ├── kilby-core-z.kicad\_sch

&#x20;   │   ├── kilby-core-z.kicad\_pcb

&#x20;   │   ├── docs/

&#x20;   │   │   └── kilby-core-z-v1-0-schematic.pdf

&#x20;   │   └── fab/

&#x20;   │       └── kilby-core-z-v1-0-gerbers.zip

&#x20;   ├── kilby-backplane-6/

&#x20;   │   ├── kilby-backplane-6.kicad\_pro

&#x20;   │   ├── kilby-backplane-6.kicad\_sch

&#x20;   │   └── kilby-backplane-6.kicad\_pcb

&#x20;   └── kilby-sys-os/

&#x20;       ├── kilby-sys-os.kicad\_pro

&#x20;       ├── kilby-sys-os.kicad\_sch

&#x20;       └── kilby-sys-os.kicad\_pcb

```



\---



\## 6. PCB Silkscreen \& Title Block Guidelines

\* \*\*Top Copper / Silkscreen Title:\*\* Use the Display Name (`Kilby Core-Z`, `Kilby Backplane-6`, `Kilby Sys-OS`) in a clean sans-serif KiCad vector font.

\* \*\*Revision \& License Marking:\*\* Include the revision code and open-hardware license on the silkscreen (e.g., `Rev 1.0 | OSHW`).

\* \*\*KiCad Title Block:\*\* Set the schematic and PCB title block `Title` field to the Display Name (e.g., `Kilby Core-Z`) and the `Revision` field to `v1.0`.

