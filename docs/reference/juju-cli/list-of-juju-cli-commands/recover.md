(command-juju-recover)=
# `juju recover`
> See also: [bootstrap](#command-juju-bootstrap), [create-backup](#command-juju-create-backup), [unregister](#command-juju-unregister)

## Summary
Recover a controller from a backup archive.

## Usage
```text
juju recover [options] <backup-file> <assertion-file>
```

### Options
| Flag | Default | Usage |
| --- | --- | --- |
| `-B`, `--no-browser-login` | false | Do not use web browser for authentication |

## Details
Controller recovery uses a backup archive and its unsigned SHA-256 assertion
to restore a controller on a replacement machine or Kubernetes namespace.
The client must be able to resolve the cloud named in the archive. On a new
workstation, add the cloud with 'juju add-cloud --client', or a Kubernetes
cloud with 'juju add-k8s --client', if it is not already available.

Recovery supports single-node LXD and MicroK8s controllers with file-backed
object storage. The replacement replays the archived databases, verifies
and restores the object store, and keeps the source controller and model
UUIDs. The client registers the controller locally and waits for its API.