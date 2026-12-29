# Claude Code on FreeBSD

- **It works through the Linux compatibility layer (linuxulator).** Inside such a session the environment reports "Platform: linux" with a Linux 5.15 kernel version, while every command it runs is FreeBSD's (BSD `sed`, `sysctl`, and so on). **Observed** on FreeBSD 14.
- **A native FreeBSD build is requested** in [anthropics/claude-code#81704](https://github.com/anthropics/claude-code/issues/81704). The earlier blocker, Bun having no FreeBSD support, is gone: Bun 1.3.14 and later have official FreeBSD builds, and Bun is in ports as `lang/bun`.
