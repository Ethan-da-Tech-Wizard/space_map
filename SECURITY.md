# Security Policy

## Supported Versions

Security fixes are applied to the latest release and the `main` branch.

| Version | Supported |
| --- | --- |
| `main` (latest `1.x`) | Yes |
| Older releases / unmaintained builds | No |

## Trust Model

SpaceMap is a **local-only desktop utility**:

- **No network surface:** SpaceMap does not open network sockets, run a local HTTP/loopback server, phone home, or transmit telemetry.
- **Local filesystem scope:** All scanning, treemap rendering, and user-initiated file operations run strictly against local filesystem paths accessible to the current OS user.
- **Compiler & binary hardening:** Release builds enable `-Wall -Wextra`, `-D_GLIBCXX_ASSERTIONS`, `-D_FORTIFY_SOURCE=2`, `-fstack-protector-strong`, PIE (`-fPIE`/`-pie`), and Full RELRO (`-Wl,-z,relro -Wl,-z,now`) on GCC/Clang, and `/GS`, `/sdl`, `/guard:cf`, `/DYNAMICBASE`, `/NXCOMPAT`, and `/HIGHENTROPYVA` on MSVC.

## Privilege Elevation Scope (`pkexec`)

SpaceMap runs with **least privilege by default** (standard user account). Privilege elevation on Linux is strictly opt-in via `--elevate`:

- **Verified binary path:** Before invoking `pkexec`, SpaceMap resolves its own executable via `std::filesystem::canonical("/proc/self/exe")` on Linux rather than trusting `argv[0]`, preventing an attacker-controlled `argv[0]` from redirecting `pkexec` to an arbitrary binary.
- **Minimal environment forwarding:** Because `pkexec` strips the environment, SpaceMap forwards only the display session variables required to attach to the local GUI (`DISPLAY`, `XAUTHORITY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`).
- **Interactive Polkit authorization:** Elevation requires explicit Polkit authentication from the local desktop user. If `pkexec` fails or is cancelled, SpaceMap continues unprivileged.
- **User responsibility:** Deletion and file-management actions performed while elevated operate with root permissions; always review targets before deleting.

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately using GitHub Private Vulnerability Reporting:

- [Report a vulnerability via GitHub Security Advisories](https://github.com/Ethan-da-Tech-Wizard/space_map/security/advisories/new)

Please include:

1. A clear description of the issue and potential impact.
2. Steps to reproduce (including OS, Qt version, compiler, and build flags).
3. Any relevant proof-of-concept or suggested remediation.

Please avoid opening public GitHub issues for unpatched security vulnerabilities.
