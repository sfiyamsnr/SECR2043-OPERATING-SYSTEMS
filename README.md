# SECR2043-OPERATING-SYSTEMS

# 🚀 Operating Systems (SECR2043-03) - Learning Portfolio & Project Reflection

Welcome to my learning portfolio and project reflection repository for the **Operating Systems (SECR2043)** course.

---

## 📑 Overall Course Reflection

The Operating Systems (SECR2043) course has been an invaluable journey into the core software layers that orchestrate computing hardware. Moving beyond high-level application development, this course forced me to reason about hardware abstraction, low-level execution models, and resource isolation.

Key personal and technical takeaways include:
* **The Linux Ecosystem Mastery:** Transitioning to a CLI-first mindset via Bash. Learning how to navigate directories, manipulate systemic access permissions, compile native C applications, and monitor kernel-level process schedules directly inside a Linux-subsystem shell environment.
* **Concurrency vs. Core Execution:** Understanding how an OS schedules processes, handles software signals, manages execution priorities, and uses defensive practices to mitigate resource contention and deadlocks.
* **Abstract Memory Layouts:** Bridging the gap between software execution and hardware realities. Discovering how memory virtualization masks physical layout limitations, giving applications a uniform, continuous block of memory to execute safely.

---

## 🛠️ Lab & Assessment Reflection

### 🔹 [Lab Assessment 1: Basic Linux Commands & GCC Compilation]
* **Concepts Focused:** Command Line Interface (CLI) navigation, hidden file visibility, standard input/output streams redirection (`>`, `>>`), pipeline text parsing, Nano text editor orchestration, and single-source compilation via GCC.
* **Implementation Details:** Executed system environment audits (`pwd`, `ls -a`), created structured workspace directories (`mkdir ~/os_lab`), and wrote raw C utilities (`sum.c`, `echo.c`) using Nano before building them into standalone execution binaries via GCC.
* **Reflection:** This lab laid the practical foundational framework for working inside a shell. Translating logic directly into C via terminal text editors and driving the compilation pipeline through command arguments demystified the transition from basic text code to actual executable runtime binaries.

### 🔹 [Lab Assessment 2: Process Monitoring & Management]
* **Concepts Focused:** Process states, job tracking, asynchronous running backgrounds (`&`), dynamic system resource oversight via `top`, task listing (`ps -e`, `pstree`), processing priorities (`renice`), and runtime signal interruption handling (`pkill`).
* **Implementation Details:** Deployed a series of multi-tier dummy operations (`mainprocess` orchestrating background instances `subprocess1` and `subprocess2`). Monitored their system behaviors, reorganized active thread priorities using `renice`, and gracefully or forcefully swept away process branches with signal automation tools.
* **Reflection:** Manipulating process lifecycles practically contextualized how operating system kernels multiplex computing tasks. Altering niceness values allowed me to observe thread scheduling priority adjustments in real-time, highlighting the importance of efficient job balancing to maintain a stable system.

### 🔹 [Lab 3: File System Management & Shell Scripting Automation]
* **Concepts Focused:** Hierarchical file directory trees, absolute vs. relative paths, file extraction, standard permissions masks (`chmod`), owner-group-public isolation mapping, and Bash shell scripting automation (`.sh`).
* **Implementation Details:** Automated a complex multi-tier directory environment generation framework. Authored a production-grade Bash script (`safiya2c.sh`) designed to dynamically re-map permission properties (octal masks like `744`, `520`, `607`) across structural nested records.
* **Reflection:** This lab demonstrated how operating systems maintain file isolation. It forced me to think cleanly about defensive permission profiles—ensuring owners maintain full manipulation permissions while strictly auditing access bounds for outside user groups.

---

## 📺 Final Group Project Reflection: "Memory Management - Paging Concept Using Netflix Scenario"

### 📄 [Architectural Simulation & Address Translation Deliverable]
* **Concepts Covered:** Logical-to-Physical Address Translation, Fixed-size Partitioning, Internal Fragmentation Mitigation, Page Tables, Frame Allocation, and Bitwise Addressing logic.
* **Core Design:** Engineered a comprehensive structural simulation in C that translates abstract logical page positions into actual physical memory layout locations. The system uses a real-world Netflix streaming architecture analogy, mapping data chunks (Movie Stream Pages) into active runtime memory locations (Physical Hardware Frames).
* **Reflection:** Simulating a static Page Table mechanism provided clarity on how modern computers bypass memory fragmentation. Witnessing how the execution engine decomposes a standard memory reference into a balanced `Page Number (p)` and `Offset (d)` to resolve the true physical address validated the elegance of paging, proving how software demands can seamlessly adapt to discontinuous hardware slots.
