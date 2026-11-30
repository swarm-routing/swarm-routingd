# swarm-routingd {#mainpage}

swarm-routingd is the Linux runtime of the org's hexagonal layout
(swarm-routing/.github#672, layer 2): a userspace daemon that runs the
protocol cores on swarm-core's ports. **Status: early.** Only a skeleton
exists (`swarm-routingd --version`, `--help`); it routes nothing yet. The
reactor, rtnetlink sync and TUN path are planned under
[epic #3](https://github.com/swarm-routing/swarm-routingd/issues/3) and are
not documented here as if they worked.

This page documents the code that exists: the command line in `src/cli.h`.

- [Install](https://github.com/swarm-routing/swarm-routingd/blob/main/docs/install.md):
  supported distributions, required tools, through vcpkg or from source.
- [Threat model](https://github.com/swarm-routing/swarm-routingd/blob/main/docs/threat-model.md):
  the untrusted inputs, the one capability (`CAP_NET_ADMIN`) and why.
- [Roadmap](https://github.com/swarm-routing/swarm-routingd/blob/main/docs/roadmap.md):
  the release ladder.
- [AGENTS.md](https://github.com/swarm-routing/swarm-routingd/blob/main/AGENTS.md):
  the golden rules, 10-13 are this repository's own.
- [Licensing](https://github.com/swarm-routing/swarm-routingd/blob/main/LICENSING.md):
  MIT OR GPL-2.0-only, the whole repository.
- [Security policy](https://github.com/swarm-routing/swarm-routingd/blob/main/SECURITY.md).
