sa-git
======

[![Build Status](https://github.com/softasap/sa-git/workflows/CI/badge.svg?event=push)](https://github.com/softasap/sa-git/actions?query=workflow%3ACI)

Installs [Git](https://git-scm.com/) — the free and open source distributed
version control system — from the distro repositories.

Supported platforms: Ubuntu (jammy, noble), Debian (bookworm, trixie),
Rocky Linux 9 (git from BaseOS/AppStream), Alpine 3.19+ (main repo).

The PPA era is over
-------------------

The legacy role enabled the `ppa:git-core/ppa` apt repository. Distro git
is current enough everywhere now, so the PPA (and its GPG key management)
was dropped in the 2026-12 port — the role installs plain distro packages
on every family.

Example of usage (all parameters are optional)

Simple

  roles:
    - {
        role: "sa-git"
      }


Molecule testing
----------------

Default scenario (libvirt/KVM, local): `make molecule-libvirt`
(= `MOLECULE_TEST_ROLE=sa-git poetry run molecule test -s default`) across
ubuntu2404, debian13, rocky9 and alpine319. Acceptance proves git actually
WORKS end-to-end: `git init` a scratch repo, configure a local user, add +
commit a file, assert the commit exists — then clean up. Docker scenario
(CI): `make molecule-docker` — geerlingguy ubuntu2404/ubuntu2604 containers
with the safe cgroup-v2 recipe; the same gold commit round-trip executes
in-container (git is pure userspace).


Copyright and license
---------------------

Code licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) or the [MIT License] (http://opensource.org/licenses/MIT).

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)
