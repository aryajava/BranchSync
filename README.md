# BranchSync

**BranchSync** adalah proyek untuk **sinkronisasi branch** (feature ↔ main/master) pada banyak repository sekaligus.
Proyek ini menerapkan **Hybrid roadmap**:

* **branchsync-core** → *engine* (API) — sumber kebenaran untuk sinkronisasi
* **branchsync-cli** → CLI `bsync` (*maintenance mode*; stabil untuk operasi harian)
* **branchsync-gui** → Aplikasi GUI (akan dikembangkan ke depan)

### Fitur yang tersedia sekarang (CLI)

* Sinkronisasi multi-repo (GitHub/GitLab)
* Strategi `rebase` atau `merge`
* Parallel sync (threaded)
* Logging detail + rotasi
* Scheduler harian (opsional)
* Mode **lokal-only** (tanpa push) via `push_on_success: false`

> **Status:** CLI **maintenance mode** (bugfix/security). Fokus fitur baru akan diarahkan ke **GUI**, dengan *engine* yang sama (core).