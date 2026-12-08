# kubevm-provider-proxmox
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fvm-api%2Fvm-api-provider-proxmox.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fvm-api%2Fvm-api-provider-proxmox?ref=badge_shield)


A [VM API](https://github.com/vm-api/vm-api)
infrastructure provider for Proxmox VE. It backs a portable
`VirtualMachine` (`vm-api.io/v1alpha1`) with a Proxmox QEMU VM: cloned from
a template, sized, configured through cloud-init, powered on and off, and
destroyed, all from the `VirtualMachine`. The VM API core controller runs in
the same process.

```
$ kubectl get vm -n team-a -o wide
NAME       POWER       READY   REASON    PROVIDER-ID             PRIMARY-IP
smoke-01   PoweredOn   True    Running   proxmox://pve-dev/100   10.99.0.181
```

That output is from a real run against Proxmox VE 9.2.9.

## Status

`v1alpha1`, first release `v0.1.0`. VM API itself is pre-release and lives at
[vm-api/vm-api](https://github.com/vm-api/vm-api) (CNCF sandbox).

Tested end to end against real Proxmox VE 9.2.9 (arm64):
- create, with the IP from the guest agent
- SSH key and hostname injection
- static IPv4
- power on/off, including `Soft` refusal and `TrySoft` fallback
- delete

The same on PVE 9.2.2 amd64 under real (nested) KVM: create, IP, SSH,
power, delete. Details, and the bugs real Proxmox found, are in
[docs/findings.md](docs/findings.md).

Not implemented yet, and reported as `UpToDate=False/UnsupportedByProvider`
when asked for: data disks, cloud-init user/network data from Secrets,
named instance types, network references, IPv6 static addresses,
`Suspended`, `deleteOnTermination: false`, and a few more listed in the
[user guide](docs/user-guide.md#what-maps-to-what).

## How it works, briefly

- You write a `VirtualMachine` and a `ProxmoxVirtualMachine` that name each other
  (two-sided link; one-sided references are ignored).
- The controller copies the portable fields into the `ProxmoxVirtualMachine`
  spec, reserves a VMID, clones the template into the allowed pool, applies
  sizing and cloud-init, grows the boot disk, and starts the VM.
- Every Proxmox operation is a task. Its UPID is recorded in status and
  polled, never waited on. Failed tasks back off exponentially.
- The controller only acts inside one Proxmox pool (`--allowed-pool`).

## Quick start

Without a Proxmox, using the bundled fake API:

```sh
kind create cluster --name kubevm-dev
make install
kubectl create namespace team-a
kubectl apply -f config/samples/credentials-fakepve.yaml
go run ./cmd/fakepve &
go run ./cmd/manager
kubectl apply -f config/samples/virtualmachine.yaml
kubectl get vm,pxm -n team-a -o wide
```

Against a real Proxmox: prepare a pool, a template and a token
([docs/proxmox-setup.md](docs/proxmox-setup.md)), create the credentials
Secret, then apply a linked pair like
[config/samples/virtualmachine.yaml](config/samples/virtualmachine.yaml).

In-cluster: `make image-build IMG=<image>` and `make deploy`, or point Flux
at `config/`.

## Docs

- [User guide](docs/user-guide.md): field reference, conditions, power,
  networking, delete, troubleshooting
- [Proxmox setup](docs/proxmox-setup.md): pool, template, token privileges
- [Development](docs/development.md): tests, a real PVE on a Mac, releasing
- [Findings](docs/findings.md): design decisions and what real Proxmox
  taught us
- [Changelog](CHANGELOG.md), [Contributing](CONTRIBUTING.md),
  [Security](SECURITY.md)

## License

[Apache-2.0](LICENSE)


[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fvm-api%2Fvm-api-provider-proxmox.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fvm-api%2Fvm-api-provider-proxmox?ref=badge_large)