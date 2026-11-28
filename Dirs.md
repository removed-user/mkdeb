### Root Prefixes

| Variable | Typical Default | Purpose |
| :--- | :--- | :--- |
| **`prefix`** | `/usr/local` | Base directory for architecture-independent files (and the default root for most other paths). |
| **`exec_prefix`** | `$(prefix)` | Base directory for architecture-dependent binaries and libraries. |

### Executables & Libraries

| Variable | Typical Default | Purpose |
| :--- | :--- | :--- |
| **`bindir`** | `$(exec_prefix)/bin` | User-facing command-line executables. |
| **`sbindir`** | `$(exec_prefix)/sbin` | System administrator binaries (daemons, system utilities). |
| **`libexecdir`** | `$(exec_prefix)/libexec` | Internal helper binaries run by other programs rather than directly by users. |
| **`libdir`** | `$(exec_prefix)/lib` | Compiled object code libraries (`.so`, `.a`) and language modules. |

### Configuration, State & Runtime Data

| Variable | Typical Default | Purpose |
| :--- | :--- | :--- |
| **`sysconfdir`** | `$(prefix)/etc` (or `/etc`) | Read-only host-specific configuration files (e.g., `.conf`, `.ini`). |
| **`sharedstatedir`** | `$(prefix)/com` | Architecture-independent modifiable data files (rarely used in practice). |
| **`localstatedir`** | `$(prefix)/var` (or `/var`) | Host-specific variable data that changes as the program runs (logs, spools, caches). |
| **`runstatedir`** | `$(localstatedir)/run` (or `/run`) | Transient runtime data like `.pid` files and Unix domain sockets. |

### Static Data, Headers & Documentation

| Variable | Typical Default | Purpose |
| :--- | :--- | :--- |
| **`datarootdir`** | `$(prefix)/share` | Root directory for read-only, architecture-independent data files. |
| **`datadir`** | `$(datarootdir)` | Application-specific static data (icons, assets, default templates). |
| **`includedir`** | `$(prefix)/include` | C/C++ header files (`.h`) for compiling against your library. |
| **`docdir`** | `$(datarootdir)/doc/$(PACKAGE)` | Documentation files (READMEs, guides, examples). |
| **`mandir`** | `$(datarootdir)/man` | Unix manual (`man`) pages (usually has subdirs like `man1`, `man8`). |
| **`infodir`** | `$(datarootdir)/info` | GNU Info documentation files. |
| **`localedir`** | `$(datarootdir)/locale` | Translation and localization message catalogs (`.mo` files). |

