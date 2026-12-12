# vNode

vNode manages Linux containers and virtual machines through Incus. This repository distributes prebuilt Linux releases and installation instructions.

**Authorization required.** vNode is proprietary. Publication grants no permission to use, copy, modify or redistribute vNode. To request permission to view the source code or run vNode, [contact Adrian](https://adr-ian.dev/contact). Wait for written approval before installing or using vNode.

## Install

Authorized operators need a Linux amd64 or arm64 host with glibc 2.39 or newer, systemd, Bash, curl, tar, gzip, awk, sha256sum and root or sudo access.

Once a [stable release](https://github.com/VertexHosting/vNode-releases/releases/latest) is available, run this from an interactive terminal on the host.

```bash
curl -fsSL https://vnode.vertexapp.net/installer | bash
```

The installer selects the CPU architecture and verifies the archive against the release checksums. It keeps existing Incus installations. On APT systems it can offer to install Incus and initialize storage and networking. On other systems, install and initialize Incus first.

Choose an existing Incus pool or configure storage during setup. Review the paths in the installation summary. With default paths, the binaries live in `/opt/vnode`, configuration in `/opt/vnode/.env` and the service unit in `/etc/systemd/system/vnode.service`. Keep the configuration private. It contains the API token.

## Verify the service

```bash
sudo systemctl status vnode.service
sudo journalctl -u vnode.service -n 50 --no-pager
```

## Manual installation

Download the archive for your CPU and `SHA256SUMS` from the same release into an empty directory. For arm64, substitute `vnode-linux-arm64.tar.gz` below.

```bash
archive=vnode-linux-amd64.tar.gz
awk -v file="$archive" '$2 == file' SHA256SUMS | sha256sum -c - &&
  tar -xzf "$archive" vnode vnode-agent &&
  sudo ./vnode install
```

Keep both executables together. Run `./vnode install --help` for unattended options. For upgrades, back up your configuration and database first. Use `--replace` with the original installation directory to retain the existing configuration.
