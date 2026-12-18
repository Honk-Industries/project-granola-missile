# Compute Resources for the CP1.5 QEMU/KVM Lab — 2024 Subaru Crosstrek 11.6-inch STARLINK

**Scope:** read-only assessment of available x86-64 compute for reproducing the three-stage CP1.5 lab (stage 1 Linux 4.9.52 guest; stage 2 QNX Neutrino boot; stage 3 QNX Hypervisor + `qvm` + nested Linux). Checks performed 2026-12-18 on Honk, mini, lando2, the tailnet, and public docs. No packages installed, no cloud resources created, no purchases.

**Bottom line:** Stage 1 and stage 2 work on Honk today with QEMU TCG; stage 1 boot to a root shell was measured at **2.3 s**. Stage 3 cannot run on any local host: QEMU TCG on Honk (and by extension mini) cannot expose Intel VMX at all, and lando2's FreeBSD 15.2 bhyve has no nested-virtualization support. The only working stage 3 path today is a short-lived Intel cloud instance launched with nested virtualization enabled (or re-imaging lando2 to bare-metal Linux, which is destructive and RAM-tight).

## 1. Inventory and virtualization capability

| Host | CPU / OS | RAM / free disk | x86-64 virtualization | Verdict |
|---|---|---|---|---|
| **Honk** (local) | Apple M5 Pro, 15 cores; macOS 27.3 (arm64) | 48 GB; **419 GB free** on `/` | QEMU 11.2.0 (Homebrew) installed; **x86 targets: TCG only** (`-accel help` → `tcg`); no HVF for x86, no KVM | **Stage 1 & 2: yes.** Stage 3: **no** (TCG cannot expose VMX) |
| **mini** (tailnet, `100.111.233.82`) | Apple M4, 10 cores; macOS 27.2.1 (arm64) | 16 GB; **37 GB free** | `kern.hv_support=1`; no QEMU, no Homebrew; arm64-only acceleration would be TCG for x86 | No advantage over Honk; disk too tight; skip |
| **lando2** (tailnet, `100.67.233.105`) | Intel i5-8265U (Whiskey Lake, 4C/8T, 1.6–3.9 GHz); FreeBSD 15.2-RELEASE amd64 | 8 GB (7,586 MB avail); **215 GB free** on 236 GB `zroot` | **VMX flag present** in dmesg; `bhyve` + `bhyvectl` in base; `vmm.ko` exists (**not loaded**); no QEMU, no vm-bhyve, no edk2/grub2-bhyve, no bhyve firmware | **Stage 1 via bhyve: possible with root.** Stage 3: **no** (bhyve has no nested VMX; 8 GB RAM also tight) |
| **muse** (tailnet, `100.83.254.15`) | unknown (tailnet OS field blank) | — | unreachable, offline; last seen 11 days ago | Not assessable |
| **iPhone** (tailnet) | iOS | — | n/a | Not usable |
| **AWS / GCP** (configured CLI / no CLI) | Intel x86-64 VMs | 16–32 GB options | Nested virtualization supported on specific families (below) | **Stage 3: yes, hourly rental** |

Other things checked and ruled out on Honk: Parallels Desktop is installed but fails to initialize (`prlctl` reports an uninitialized install, no VMs); Apple `container` CLI 1.8.0 exists but its service is not running and it is arm64-only; QEMU 11.2.0 has HVF only for `qemu-system-aarch64`, not `qemu-system-x86_64`.

### What the checks actually returned

- **Honk accelerators:** `qemu-system-x86_64 -accel help` → `Accelerators supported in QEMU binary: tcg`; `-accel hvf` → `invalid accelerator hvf`; `-accel kvm` → `invalid accelerator kvm`. `qemu-system-aarch64 -accel help` → `hvf tcg`.
- **VMX under TCG is absent:** `qemu-system-x86_64 -accel tcg -cpu max,+vmx ...` prints `warning: TCG doesn't support requested feature: CPUID[eax=01h].ECX.vmx [bit 5]` (same for `qemu64,+vmx`). This is a hard blocker for `qvm`, which needs VT-x + EPT.[13]
- **lando2 CPU:** dmesg `Features2=...<...VMX...>`, `device vmx` in `sysctl -a`; `kldstat` has no `vmm`; `/boot/kernel/vmm.ko` is present; `/boot/loader.conf` has no `vmm_load`; `sudo -n true` → password required. i5-8265U specs list VT-x, VT-x with EPT, VT-d, 4C/8T, 15 W.[9] FreeBSD's bhyve requires EPT and unrestricted-guest support for multiprocessor Linux guests.[5]
- **lando2 bhyve build:** `strings /usr/sbin/bhyve` has no `x86.nested`, and the 15.2 man page and release notes have no nested-virtualization entry; bhyve nested support is still an unmerged review (D61708, Nov 2026).[6][7][8]
- **Existing lab state:** `lab/logs/stage1-boot.log` already shows the factory 4.9.52 kernel reaching `sh-3.2#`; a QEMU instance was already listening on `127.0.0.1:17000/17001` during this check (use another `hostfwd` port for a parallel run).
- **AWS CLI:** `aws sts get-caller-identity` works and `aws ec2 describe-instance-types` reports `nested-virtualization` for `c7i.2xlarge` and `m7i.2xlarge` in `us-east-2`; `describe-instances` and `describe-images` returned `AuthFailure` with the current role, so the configured credentials are not proven able to list or launch instances.

## 2. Stage-by-stage performance estimate

| Stage | Honk (TCG) | Cloud Intel VM (nested KVM) | lando2 bare-metal Linux KVM |
|---|---|---|---|
| **1. Linux 4.9.52 + rootfs** | **Measured: 2.26 s** to shell (2 vCPU, `-m 2048`); 2.54–2.61 s with 4 vCPU. CPU-bound work ≈ **15–18× slower** than native | Seconds to shell; native-class | Seconds; hardware-accelerated |
| **2. QNX Neutrino boot** | Works in principle: article uses `-accel tcg -cpu max -m 8192 -smp 4 -kernel hv-original.elf` and reaches QNX high-address code in `HLT`.[1] Honk has RAM for `-m 8192` | Seconds; `hv-lab.elf` with `-enable-kvm -cpu host` | Works; 8 GB host leaves ~6 GB for guest |
| **3. QNX + `qvm` + nested Linux** | **Impossible:** `qvm` needs VT-x/EPT; QEMU TCG cannot expose VMX (verified warning above) | **Works** (the article's setup): `-enable-kvm -cpu host -m 8192 -smp 4`; nested Linux then boots inside `qvm`[1] | Not on FreeBSD: bhyve has no nested VMX. Only if lando2 is re-imaged with Linux and KVM |

**CPU measurement:** 64 MB of zeros hashed with `sha256sum` inside the stage-1 guest took **2.564 s** (`user 2.10 s`) under TCG; the same 64 MB on Honk natively (`shasum -a 256`) took **0.141 s** (`user 0.127 s`). Treat ~15–18× as a single-thread TCG overhead ballpark, not a precise benchmark (different hash implementations). Boot is fast because it is mostly device init; interactive service work will feel the per-instruction slowdown.

**Memory and disk budget:**

| Item | Footprint |
|---|---|
| Extracted CP1.5 package (`lab/extracted/mid/pkg`) | **4.3 GB** (`Linux_rfs.img` 2.5 GB, `QNX_rfs.img` 430 MB, `hvImage_abl_emmc.img` 28 MB, `bzImage` 6.2 MB) |
| Stage 1 run | 2 GB guest RAM, 2 vCPU; `snapshot=on` means writes go to a temporary overlay |
| Stage 3 run (article) | **8 GB guest RAM**, 4 vCPU, plus a **4 GB** `linux-sd.qcow2` overlay backed by `Linux_rfs.img`; host needs ~12–14 GB RAM |
| Working disk per lab copy | ~10–12 GB; budget **20 GB** |

## 3. Cloud x86 options for stage 3

| Provider | Nested-capable shapes | Approx. on-demand price (Dec 2026, Linux) | Enable nested | Notes |
|---|---|---|---|---|
| **AWS EC2** | C7i, C8i, M7i, M8i, R7i, R8i, X8i, I7i families[2] | `c7i.2xlarge` 8 vCPU/16 GB **$0.357/hr**; `m7i.2xlarge` 8 vCPU/32 GB **$0.403/hr** (us-east-1)[11] | `--cpu-options "NestedVirtualization=enabled"` or Enable in launch wizard[2] | No extra charge; KVM is the supported L1 hypervisor; AWS recommends bare metal only for latency-sensitive work. 16 GB is workable for `-m 8192`; 32 GB is safer |
| **Google Compute Engine** | N1, N2, N4 (and M4/M4N; not E2, not ARM, not most AMD)[3] | `n2-standard-4` 4 vCPU/16 GB **$0.194/hr**; `n2-standard-8` 8 vCPU/32 GB **$0.389/hr** (us-central1)[11] | `gcloud compute instances create NAME --enable-nested-virtualization ...`[4] | Only Linux KVM as L1; `gcloud` is not installed on Honk |
| **Azure** | Dv3/Dsv3, Ev3/Esv3, Dv4/Dsv4, Ev4/Esv4, Dv5/Dsv5, Ev5/Esv5, Fsv2, M-series[12] | roughly $0.19–0.40/hr for 4–8 vCPU; check current pricing | Size must support nested virtualization | No `az` CLI on Honk |
| **Hetzner dedicated** | AX41 (Ryzen 5 3600, 6C/12T, 64 GB) or similar | **~€59–82/month** before tax[10] | None; KVM runs on bare metal | Overkill for a short experiment; good if this becomes a multi-week lab |

A 10-hour cloud session on `c7i.2xlarge` or `n2-standard-8` is roughly **$4** compute plus ~$1–3 for a 20–30 GB disk. Stop/deallocate the instance after copying logs; do not leave it running.

## 4. Recommendation

1. **Do stage 1 and stage 2 on Honk now.** QEMU 11.2.0 is installed, the package is already extracted, and stage 1 boots in ~2.3 s. Use Honk, not mini. Expect roughly an order of magnitude slowdown for CPU-heavy user-space work under TCG, which is acceptable for shell work, service stubbing, log collection, and RTSP checks.
2. **Do stage 3 on a short-lived Intel cloud VM with nested virtualization explicitly enabled.** Start with AWS `c7i.2xlarge` in `us-east-2` (already the configured CLI region) or `m7i.2xlarge` if 32 GB is wanted; fall back to GCP `n2-standard-8 --enable-nested-virtualization` if AWS launch permission is unavailable. Verify `/dev/kvm`, `nested=Y`, `enable_apicv=Y`, `enable_shadow_vmcs=Y` before copying the lab, then run the article's `-enable-kvm -cpu host` command. This is the only path that reproduces the article's L0→L1→L2 stack without buying hardware.
3. **Optional local fallback: lando2 as a bare-metal Linux KVM host.** It is the only local x86-64 machine with VT-x/EPT. But FreeBSD bhyve cannot pass VMX to QNX, and 8 GB RAM is below the article's 8 GB-guest + nested-Linux configuration. Re-imaging lando2 to Linux is destructive and should only be done with owner approval; if attempted, use a trimmed QNX IFS, `-m 6144` or less, and a 1–2 GB nested Linux. Keeping FreeBSD on lando2 gives at most a faster stage 1 via bhyve (needs root to `kldload vmm`), not stage 3.
4. **Do not pursue:** mini (same TCG-only ceiling, 37 GB free), Parallels/`container` on Honk (arm64 only, uninitialized), or bhyve nested on lando2 (unmerged patch).

## 5. Commands

### Inventory (read-only; all were run for this assessment)

```bash
# Honk
sysctl -n kern.hv_support hw.model hw.ncpu hw.memsize
/opt/homebrew/bin/qemu-system-x86_64 --version
/opt/homebrew/bin/qemu-system-x86_64 -accel help
/opt/homebrew/bin/qemu-system-x86_64 -accel tcg -cpu max,+vmx -machine pc -m 128 \
  -display none -serial none -monitor none -S   # warns: TCG doesn't support ... vmx
/Applications/Tailscale.app/Contents/MacOS/Tailscale status

# lando2 (SSH key: ~/.ssh/id_ed25519; user: sein)
ssh -i ~/.ssh/id_ed25519 sein@100.67.233.105 \
  'uname -a; sysctl hw.model hw.ncpu hw.physmem; grep -i vmx /var/run/dmesg.boot; \
   ls -l /boot/kernel/vmm.ko; kldstat; /usr/sbin/bhyve -h; sudo -n true'

# mini (SSH key: ~/.ssh/id_ed25519_honk_to_mini; user: sein)
ssh -i ~/.ssh/id_ed25519_honk_to_mini sein@100.111.233.82 \
  'sw_vers; sysctl -n hw.model hw.memsize hw.ncpu kern.hv_support; df -h /'
```

### Stage 1 on Honk (verified; use a free `hostfwd` port)

```bash
LAB="/Users/sein/Hermes Projects/honk-industries/project-granola-missile/lab/extracted/mid/pkg"
/opt/homebrew/bin/qemu-system-x86_64 \
  -machine pc -accel tcg -cpu max -m 2048 -smp 2 \
  -kernel "$LAB/NAVIHVOS/bzImage" \
  -drive "file=$LAB/NAVILRFS/Linux_rfs.img,format=raw,if=virtio,snapshot=on" \
  -append 'root=/dev/vda rootfstype=ext4 rw rootwait console=ttyS0,115200 init=/bin/sh virtionet=a0:b0:c0:d0:e0:f1;eth_inter;10.0.2.15;255.255.255.0' \
  -netdev user,id=n0,hostfwd=tcp:127.0.0.1:27000-:7000 \
  -device virtio-net-pci,netdev=n0,mac=a0:b0:c0:d0:e0:f1 \
  -display none -serial stdio -monitor none -no-reboot
```

Measured time from launch to `sh-3.2#`: **2.26 s** (`-smp 2`), **2.54 s** (`-smp 4`), **2.61 s** (`-smp 4`, `-accel tcg,thread=multi`).

### Stage 2 on Honk (QNX boot; article's shape, not timed here)

```bash
/opt/homebrew/bin/qemu-system-x86_64 \
  -machine pc -accel tcg -cpu max -m 8192 -smp 4 \
  -kernel work/hv-original.elf \
  -display none -serial stdio \
  -monitor unix:work/qnx-original-monitor.sock,server=on,wait=off \
  -no-reboot
```

### Stage 3 on a cloud Intel VM (nested KVM)

Host preflight, matching the article's checks:[1]

```bash
qemu-system-x86_64 --version
test -r /dev/kvm && test -w /dev/kvm && echo KVM_ACCESS_OK
cat /sys/module/kvm_intel/parameters/nested           # expect Y
cat /sys/module/kvm_intel/parameters/enable_apicv     # expect Y
cat /sys/module/kvm_intel/parameters/enable_shadow_vmcs  # expect Y
```

Launch on AWS (requires a role with EC2 run permission; no extra nested charge):[2]

```bash
aws ec2 run-instances \
  --image-id <ubuntu-24.04-ami> --instance-type c7i.2xlarge \
  --cpu-options "NestedVirtualization=enabled" \
  --key-name <key> --region us-east-2
# or resize an existing stopped instance:
# aws ec2 modify-instance-cpu-options --instance-id i-... --nested-virtualization enabled
```

Launch on GCP instead (needs `gcloud`):[4]

```bash
gcloud compute instances create cp15-stage3 \
  --machine-type=n2-standard-8 --zone=us-central1-a \
  --enable-nested-virtualization \
  --image-family=ubuntu-2404-lts --image-project=ubuntu-os-cloud
```

Then, on the KVM host (the article's stage 3 command):[1]

```bash
qemu-system-x86_64 \
  -machine pc -enable-kvm -cpu host -m 8192 -smp 4 \
  -kernel work/hv-lab.elf \
  -device sdhci-pci \
  -drive if=none,id=sd0,file=work/linux-sd.qcow2,format=qcow2,snapshot=on \
  -device sd-card,drive=sd0 \
  -chardev socket,id=qnxser,host=127.0.0.1,port=18001,server=on,wait=off,logfile=logs/qnx-host-serial.log \
  -serial chardev:qnxser \
  -chardev socket,id=linuxser,host=127.0.0.1,port=18002,server=on,wait=off,logfile=logs/qnx-linux-serial.log \
  -serial chardev:linuxser \
  -monitor unix:work/qnx-monitor.sock,server=on,wait=off \
  -display none -no-reboot
```

### lando2 (root-gated; **not run**, listed for planning only)

```bash
# On FreeBSD, stage 1 under bhyve (needs root; no nested-virt support in 15.2)
sudo kldload vmm
sudo pkg install vm-bhyve edk2-bhyve    # not installed today
# vm-bhyve guest needs the Linux_rfs.img copied over (~2.5 GB) and a UEFI boot config
```

## 6. Confidence and open questions

- **Verified on Honk (2026-12-18):** QEMU 11.2.0, x86 accelerators are TCG-only, TCG refuses VMX, stage 1 boots to shell in ~2.3 s, 419 GB free disk, 48 GB RAM.
- **Verified on lando2 (2026-12-18):** FreeBSD 15.2 amd64, i5-8265U 4C/8T, 8 GB RAM, 215 GB free, VMX flag present, `vmm.ko` present but not loaded, no bhyve nested support, no QEMU/vm-bhyve/edk2, sudo needs a password.
- **Public-doc based:** Intel EPT/UG on i5-8265U, bhyve nested patch status, cloud nested support/pricing.
- **Not verified:** that lando2's firmware has VT-x enabled in BIOS (VMX CPUID flag suggests yes, but `vmm.ko` was not loaded); cloud instance launch under the current AWS role (EC2 read calls returned `AuthFailure`); actual stage 2/3 wall-clock times (not run here); exact vCPU count accepted by `qvm` on a 4-vCPU cloud instance.

## Sources

[1] https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation — Sparktour: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM (local copy `sources/sparktour.txt`)
[2] https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html — AWS: Use nested virtualization to run hypervisors in Amazon EC2 instances
[3] https://docs.cloud.google.com/compute/docs/instances/nested-virtualization/overview — Google Cloud: About nested virtualization
[4] https://docs.cloud.google.com/compute/docs/instances/nested-virtualization/enabling — Google Cloud: Enable nested virtualization
[5] https://docs.freebsd.org/en/books/handbook/virtualization/ — FreeBSD Handbook: Virtualization (bhyve requires EPT/UG; host setup)
[6] https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=250962 — FreeBSD bug 250962: bhyve does not support nested virtualization
[7] https://reviews.freebsd.org/D61708 — FreeBSD review D61708: vmm: Add nested virtualization for Intel CPUs (proposed, Nov 2026)
[8] https://www.freebsd.org/releases/15.2R/relnotes/ — FreeBSD 15.2-RELEASE Release Notes (no bhyve nested-virt entry)
[9] https://intel.com/content/www/us/en/products/sku/149088/intel-core-i58265u-processor-6m-cache-up-to-3-90-ghz/specifications.html — Intel Core i5-8265U: 4C/8T, 15 W, VT-x, VT-x with EPT, VT-d
[10] https://cloudtier.io/baremetal/hetzner/ax41/ — Hetzner AX41 pricing/spec tracker (Dec 2026; third-party)
[11] https://www.doit.com/compute/compute/aws/us-east-1/c7i.2xlarge and https://instances.usage.ai/aws/ec2/m7i.2xlarge; https://www.economize.cloud/resources/gcp/pricing/compute-engine/n2-standard-4/ — on-demand price trackers, Dec 2026 (third-party)
[12] https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv3-series — Azure Dsv3 series (Nested Virtualization: Supported); Azure nested support list via Microsoft Q&A
[13] https://qnx.com/developers/docs/7.1/com.qnx.doc.hypervisor.user/topic/virt/qvm.html — QNX Hypervisor docs: `qvm` sets up EPT on x86
