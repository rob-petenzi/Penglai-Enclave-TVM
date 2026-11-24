# Penglai TVM

![Penglai logo](docs/images/penglai_logo.jpg)

Penglai is an enclave system for RISC-V. TVM provides isolation through protected page tables and supports inter-enclave communication, secure storage and other features. See the [Penglai documentation](https://penglai-doc.readthedocs.io/en/latest/).

This repository builds Linux 6.1.32 (`Penglai-Linux-TVM`), OpenSBI 1.1 (`Penglai-Opensbi-TVM`), a Buildroot guest, the Penglai driver and `hello-world` enclave example (`Penglai-sdk-TVM`), and QEMU (`penglai-qemu`).

From the `tee-analysis` workspace root on the host:

```sh
git submodule update --init keystone
git -C keystone submodule update --init buildroot
git -C penglai-TVM submodule update --init --recursive Penglai-Linux-TVM Penglai-Opensbi-TVM Penglai-sdk-TVM penglai-qemu
podman build -t tee-analysis containers/
podman run --rm -it -v "$PWD:/workspace:rw" -w /workspace/penglai-TVM tee-analysis bash
```

Inside the container:

```sh
make run-qemu
# or run on the shared gem5 baseline board:
make run-gem5
```

`make run-qemu` builds any missing artifacts (Buildroot toolchain, Linux 6.1.32, OpenSBI 1.1, driver, SDK `hello-world` example, `rootfs.ext2`, and QEMU) under `build/` and launches QEMU. Override guest resources with `make run-qemu MEMORY=4G CPUS=4`, or build without booting via `make build`.

Log in as `root` with password `penglai`, then load the driver and run the example:

```sh
modprobe penglai
cd /usr/share/penglai/tvm && ./host ./hello-world
```

Penglai TVM is distributed under the Mulan Permissive Software License, Version 1.
