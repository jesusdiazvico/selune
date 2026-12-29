# Evaluating Silverfire ECDSA with Selûne

<details id="table-of-contents">
<summary><strong>Table of contents</strong></summary>

- [Terms](#terms)
- [How does Selûne help evaluate Silverfire ECDSA?](#how-does-selûne-help-evaluate-silverfire-ecdsa)
- [1. Prepare the host](#1-prepare-the-host)
- [2. Start the VM](#2-start-the-vm)
- [3. Verify one signature](#3-verify-one-signature)
- [4. Cross-check signatures and measure performance](#4-cross-check-signatures-and-measure-performance)
  - [Check interoperability](#check-interoperability)
  - [Measure native performance](#measure-native-performance)
  - [Compare implementations and targets (optional)](#compare-implementations-and-targets-optional)
- [5. Check the scope of the proofs](#5-check-the-scope-of-the-proofs)
- [6. Leave the VM](#6-leave-the-vm)
  - [Save a report (optional)](#save-a-report-optional)
  - [Refresh a running guest](#refresh-a-running-guest)
  - [Stop, resume or delete](#stop-resume-or-delete)
- [7. Inspect the ECDSA tests and implementation](#7-inspect-the-ecdsa-tests-and-implementation)
  - [Trace one result from input to implementation](#trace-one-result-from-input-to-implementation)
  - [Check the other results against the source](#check-the-other-results-against-the-source)
- [8. Plan an evaluation of another cryptographic construction](#8-plan-an-evaluation-of-another-cryptographic-construction)
  - [8.1. Example with a verifiable random function (VRF)](#81-example-with-a-verifiable-random-function-vrf)

</details>

<details id="terms">
<summary><strong>Terms</strong></summary>

**Where commands run**

- **Host and guest.** The host is the machine with your Git checkout.
  The guest is the Ubuntu virtual machine (VM) where you build and run the
  experiments. `vagrant ssh` opens a shell in the guest over Secure Shell
  (SSH). `exit` returns you to the host.
- **Vagrant** manages the VM from the host. The [Vagrantfile](Vagrantfile)
  selects a base image (a *box*) and defines the setup scripts that install
  tools in the guest. Running those scripts is called *provisioning*.
- **libvirt, QEMU and KVM.** The `vagrant-libvirt` plugin lets Vagrant
  manage the VM through libvirt. QEMU provides the virtual hardware and
  Linux's KVM lets the guest use the CPU's virtualization features.
- **rsync** copies selected files from the host to `~/selune` in the guest.
  This sync is one way. Edit sources on the host and [copy reports back](#save-a-report-optional)
  from the guest.

**Building and running the code**

- **Selûne** is the project in this repository. Its command-line tool,
  [`./bin/selune`](../../../bin/selune), runs the proof checks in [step 5](#5-check-the-scope-of-the-proofs).
- **MoonBit** is the language of the `.mbt` files. **Moon** (`moon`) is its
  build tool. It invokes the compiler (`moonc`), runs tests (`moon test`)
  and builds and launches programs (`moon run`). The guest installs the
  versions specified in [`toolchain.lock`](../../../toolchain.lock).
- **Make** (`make`) follows a [Makefile](cag31_interop/Makefile) to build
  and run the interoperability test. **Clang** compiles the C code.
  **Node.js** runs the JavaScript that coordinates the comparisons.
- **Build target** means the kind of program Moon produces. `native` runs
  directly on the guest CPU. The optional benchmark also builds JavaScript
  (`js`) and two forms of WebAssembly (`wasm` and `wasm-gc`). The latter
  uses WebAssembly's garbage collection features.
- **Runner** means the program that calls the code under test and reports
  the results. The [native runner](bench/mbt/native_runner/main.mbt#L1295)
  can print an acceptance count for one example or a full benchmark report.
- **FFI** stands for *foreign function interface*. It lets the
  [native MoonBit verifier](../../../libs/crypto_ecdsa/verify_native.mbt#L59)
  call C code, which can select CPU-specific assembly generated from
  [Jasmin](../../../libs/crypto_jasmin/jazz/), a low-level language for cryptography.

**Which ECDSA implementation does what?**

An **oracle** here is an implementation used for comparison. In the
[interoperability test](#check-interoperability), Silverfire and each of
four peers take turns signing and verifying each other's signatures.

| Implementation | Role in this tutorial |
| --- | --- |
| [Silverfire ECDSA](../../../libs/crypto_ecdsa/) | The optimized ECDSA implementation in Selûne's [Silverfire library](../../../README.md#silverfire). The benchmark builds it for several targets. |
| [BigInt reference](reference/ecdsa.mbt#L231) | A separate MoonBit implementation using arbitrary-precision integers. [Step 3](#3-verify-one-signature) compares its verifier (`--naive-verify-k1`) with Silverfire's (`--core-verify-k1`). |
| OpenSSL and libgcrypt | Two cryptographic libraries that the [C test program](cag31_interop/cag31_c_oracle.c#L779) calls as separate peers on both curves. |
| Nettle, Hogweed and GMP | One peer. It uses Nettle's public-key library, Hogweed, for P-256. For secp256k1 the test program implements the curve arithmetic using GMP, a multiple-precision arithmetic library. |
| Node.js `node:crypto` | The fourth peer. Its JavaScript interface uses OpenSSL internally, so the two peers share code. |
| Bitcoin Core's `libsecp256k1` | An additional comparison for secp256k1 only, when available in the [optional benchmark](#compare-implementations-and-targets-optional). |

**Reading test results, timings and proofs**

- **Test vector, corpus and fixture.** A vector pairs inputs with an
  expected result. A corpus collects vectors. The [frozen corpus](frozen-corpus.json)
  keeps the examples fixed across runs. A fixture is data prepared for a
  test program, such as the [MoonBit arrays](bench/mbt/wycheproof_corpus.mbt).
- **[Project Wycheproof](https://github.com/C2SP/wycheproof)** publishes
  cryptographic test vectors, including unusual inputs and malformed
  signatures. A *match* means the verifier made the expected decision,
  including rejection.
- **Verification profile.** A profile specifies which signatures to accept.
  Both [profiles tested here](#measure-native-performance) require
  Distinguished Encoding Rules (DER) for `r` and `s`. The Bitcoin profile
  also requires the smaller of `s` and `n − s` (low-S), where `n` is the
  group order. The P-256 profile accepts either form.
- **Receipt and `jq`.** A receipt is a machine-readable record of a run.
  The command-line tool `jq` selects and formats fields from JSON files.
  For example, `jq '.corpora.wycheproof_k1_all.strict_matched' _build/native.json`
  prints `464` if every decision matches in the secp256k1 suite.
- **Signing kernel and custody.** The kernel signs and encodes the signature.
  The custody measurement also includes managing the key, checking the new
  signature and writing a journal entry.
- **Batch, median and p95.** The runner times a group of operations (a batch)
  and divides by the group size. The median and p95 are the 50th and 95th
  percentiles of those averages. These timings cannot establish that the
  code runs in constant time (`ct`).
- **Contract and proof goal.** A contract states what a function assumes
  and guarantees. MoonBit generates logical claims (*goals*) to check it.
  For example, one [contract](../../../libs/crypto_proof_kernels/kernels.mbt#L136)
  concerns the last permitted signing retry.
- **Why3, Z3 and cvc5.** When Selûne invokes `moon prove`, Why3 coordinates
  the work of automated solvers such as Z3 and cvc5. A proved goal covers
  the stated claim under the selected integer model.
- **Lean** is a proof assistant. A [separate Lean project](../../../formal/ecdsa_ref/README.md#refinement-ladder)
  tracks the work needed to show that the optimized code implements a
  mathematical model of ECDSA. Step 5 does not run Lean.

</details>

## How does Selûne help evaluate Silverfire ECDSA?

This tutorial evaluates [**Silverfire ECDSA**](../../../libs/crypto_ecdsa/),
Selûne's optimized implementation of the Elliptic Curve Digital Signature
Algorithm (ECDSA). It is part of [Silverfire](../../../README.md#silverfire),
Selûne's cryptography library. In an Ubuntu 26.04 VM, you test functional
correctness on known inputs, check interoperability and measure signing
and verification times on **secp256k1** and **P-256** (also called
**secp256r1**). You then examine which claims have formal proofs.

**Only step 5 invokes the Selûne command-line tool.** In steps 2–4,
Moon, Make and Node.js run tests and benchmarks supplied by the Selûne
repository. You can follow the entire tutorial without a coding agent.

| Step | What runs | What to look for |
| --- | --- | --- |
| [1. Prepare the host](#1-prepare-the-host) | Standard Vagrant, libvirt and KVM setup. This step uses no Selûne tools. | Your account can access KVM and libvirt. |
| [2. Start the VM](#2-start-the-vm) | The [Vagrantfile](Vagrantfile) uses Selûne's [installer](../../../scripts/install-locked-tools.sh) and [version pins](../../../toolchain.lock) for MoonBit, Z3 and cvc5. Moon runs the [BigInt reference tests](reference/frozen_corpus_test.mbt#L328). | Three reference tests pass. The first Silverfire check comes in step 3. |
| [3. Verify one signature](#3-verify-one-signature) | Moon builds Selûne's [native runner](bench/mbt/native_runner/main.mbt#L1316). It gives Silverfire and the BigInt verifier the same public key and signature, changing only the message digest. | Both accept the original and reject the altered input. Expect the counts `1`, `0`, `1`, `0`. |
| [4. Check interoperability](#check-interoperability) | Make builds the test programs. The [Node.js coordinator](cag31_interop/cag31_runner.mjs#L312) pairs Silverfire with four peers. | Each side verifies the other's signatures and rejects altered inputs in the tested cases. |
| [4. Measure performance](#measure-native-performance) | The [benchmark runner](bench/mbt/native_runner/main.mbt#L1445) times signing and verification and checks Wycheproof vectors. The [optional comparison](#compare-implementations-and-targets-optional) adds libraries and build targets. | Read times per operation for this build and machine. Check agreement with expected acceptances and rejections separately. |
| [5. Check the proofs](#5-check-the-scope-of-the-proofs) | [`./bin/selune prove`](../../../bin/selune#L1643) resolves the proof targets, configures Why3, invokes [`moon prove`](../../../bin/selune#L1624) and summarizes the results. | Each proved goal establishes a specific claim under the selected integer model and assumptions. |

**What work does Selûne save?** You could build equivalent checks with
standard tools. For example, [Node.js](cag31_interop/cag31_runner.mjs#L281)
hashes the message as it signs, while the [Silverfire test program](cag31_interop/mbt/main.mbt#L210)
signs a digest computed in advance. Selûne's comparison code prepares
both inputs, converts signature formats and records mismatches. For the
proofs, you can reuse existing contracts and run both packages under
each integer model without configuring the prover for each package by hand.

**How far do the proofs reach?** The [signer's retry loop](../../../libs/crypto_ecdsa/sign.mbt#L4725)
calls [`rfc6979_retry_allowed`](../../../libs/crypto_proof_kernels/kernels.mbt#L136),
one of the helpers checked in step 5. Its contract covers which retry
indices are allowed. [Section 7](#7-inspect-the-ecdsa-tests-and-implementation)
shows how to trace that claim to the implementation.

> **Limitations**
>
> This tutorial evaluates the existing implementation. It does not cover
> **iterative optimization**. A successful run does not certify the security
> of Silverfire ECDSA. End-to-end correctness, constant-time execution and
> safe production key handling require further evidence.
>
> **Future work for this tutorial.** A useful extension would show how to
> use Selûne to reduce secp256k1 verification time. Start with a
> [baseline measurement](#measure-native-performance), identify a bottleneck
> and try one code change. Repeat the benchmark under the same conditions
> and rerun the correctness tests, interoperability checks and relevant
> proofs. Use the results to decide whether to keep the change and what
> to try next.

Use only the supplied test keys, which are publicly known. Review the
[Vagrantfile](Vagrantfile) before use. It runs on the host and copies
selected sources into a guest with network access. The tests and
benchmarks run directly in the guest without an additional Selûne
process sandbox.

Follow steps 1–3 for a quick check. Steps 4 and 5 are independent, so you
can run either or both before leaving the VM in step 6. Stop if a command
fails. Expand the notes for tool options, sample output and interpretation.
Samples are trimmed, and prompts, paths, package counts and timings can vary.

## 1. Prepare the host

Use an x86-64 Ubuntu 26.04 **host** with hardware virtualization enabled, a full
checkout and [Vagrant](https://developer.hashicorp.com/vagrant/install)
installed. The tested combination was Vagrant 2.4.9 and vagrant-libvirt 0.12.2.
The VM gets four virtual CPUs and 6 GiB of RAM.

Install the [provider prerequisites](https://vagrant-libvirt.github.io/vagrant-libvirt/installation.html),
then check Vagrant and install its libvirt plugin as your regular user.

```bash
sudo apt-get update
sudo apt-get install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \
  ovmf-generic rsync openssh-client build-essential pkg-config libvirt-dev \
  libxml2-dev libxslt1-dev zlib1g-dev
vagrant --version
vagrant plugin install vagrant-libvirt --plugin-version 0.12.2
```

<details>
<summary>Host packages needed by the VM and the libvirt plugin</summary>

- `qemu-system-x86` runs the virtual machine. KVM lets it use hardware
  virtualization. `libvirt-daemon-system` and `libvirt-clients` provide the
  system service and management tools.
- `ovmf-generic` supplies the UEFI firmware at `/usr/share/ovmf/OVMF.fd`
  that this Ubuntu image needs to boot.
- `rsync` copies sources and `openssh-client` connects to the guest.
- `build-essential`, `pkg-config` and the `-dev` packages provide compilers,
  library metadata and headers for building the provider's native extensions.

</details>

<details>
<summary>vagrant --version — check the host CLI</summary>

`--version` prints the installed Vagrant version and exits.

```text
Vagrant 2.4.9
```

This is the host program that reads the Vagrantfile. You will check the
guest OS and compiler separately.

</details>

<details>
<summary>vagrant plugin install — add the libvirt provider</summary>

A provider is the interface Vagrant uses to manage a VM. `plugin install`
adds `vagrant-libvirt` to your user's Vagrant installation.
`--plugin-version 0.12.2` selects the tested release.

```text
Installed the plugin 'vagrant-libvirt (0.12.2)'!
```

The provider is installed. The next two checks test your access to it.

</details>

Check that your user can access KVM and connect to libvirt. Expect
`KVM available` and a VM list, which can be empty.

```bash
test -r /dev/kvm && test -w /dev/kvm && echo "KVM available"
virsh -c qemu:///system list
```

If `KVM available` is missing, check that virtualization is enabled and
your user has read and write access to `/dev/kvm` through the `kvm` group.

<details>
<summary>virsh list — check the system libvirt connection</summary>

`virsh` is libvirt's command-line client. `-c qemu:///system` selects
the local system QEMU service. `list` shows running VMs.

```text
 Id   Name   State
--------------------
```

An empty table means the connection worked and no VM is running there.
For a permission error, check your `libvirt` group membership. Log out and
back in after any group changes.

</details>

## 2. Start the VM

Start in the **repository root on the host**. Run all Vagrant commands
from `examples/oracles/ecdsa`, where the Vagrantfile lives. The first boot
needs internet access. Wait for `Total tests: 3, passed: 3, failed: 0.`
before connecting.

```bash
cd examples/oracles/ecdsa
vagrant up --provider=libvirt
vagrant ssh
```

<details>
<summary>vagrant up — boot Ubuntu and provision the guest</summary>

`up` creates or starts the VM. `--provider=libvirt` selects the plugin
installed above. The provider uses KVM and exposes the host CPU model to
the guest. On first boot Vagrant downloads the pinned
[Bento Ubuntu 26.04 box](https://portal.cloud.hashicorp.com/vagrant/discover/bento/ubuntu-26.04)
and copies the selected files to `/home/vagrant/selune`.

Provisioning installs Clang, Make, the C libraries, Node.js and `jq`.
It installs MoonBit and the Z3 and cvc5 solvers using
[the repository lock file](../../../toolchain.lock), writes `~/selune-env`
and runs the reference tests explained below.

```text
Bringing machine 'default' up with 'libvirt' provider...
==> default: Machine booted and ready!
==> default: Rsyncing folder: ... => /home/vagrant/selune
    default: Total tests: 3, passed: 3, failed: 0.
```

`default` is the Vagrant machine name. The boot message means SSH is ready.
The last line confirms that provisioning reached the test suite. If a
download failed, restore connectivity and [retry provisioning](#refresh-a-running-guest)
before continuing.

</details>

<details>
<summary>vagrant ssh — open a guest shell</summary>

`ssh` uses Vagrant's connection settings and SSH key for the default VM.
No hostname or port is needed. A typical prompt is

```text
vagrant@selune-ecdsa:~$
```

You are now the `vagrant` user in the guest's home directory (`~`).
The host shell waits until you leave SSH.

</details>

In the **guest**, run the first two lines at the start of **every SSH session**
to load the pinned MoonBit and solver versions and enter the example directory.
On the first visit, use the last two lines to check for Ubuntu 26.04 LTS and
the compiler version below. Stay in this shell through step 5.

```bash
source ~/selune-env
cd ~/selune/examples/oracles/ecdsa
grep PRETTY_NAME /etc/os-release
moon version --all
```

If `~/selune-env` is missing, check that provisioning finished successfully.

<details>
<summary>moon version --all — identify the compiler and runtime</summary>

`moon` is MoonBit's build tool. `version --all` includes the other tools in
the installation. Paths are omitted here.

```text
moon 0.1.20261218 (6ec65ea 2026-12-18)
moonc v1.0.0-rc3+59b6157b9 (2026-12-22)
moonrun 0.1.20261218 (6ec65ea 2026-12-18)
```

Check the `moonc` compiler revision against the lock. `moonrun` is the
WebAssembly runtime. The native tests below run Linux executables.

</details>

To repeat the provisioner's **reference tests** in the guest, run

```bash
moon -C reference test --frozen --deny-warn --release --target native \
  frozen_corpus_test.mbt
```

<details>
<summary>moon test — check the independent BigInt implementation against fixed answers</summary>

`-C reference` makes Moon run in the reference module without changing your
shell's directory. `test` selects the tests in
[`frozen_corpus_test.mbt`](reference/frozen_corpus_test.mbt). The following
options apply to the other Moon commands in this guide too.

- `--frozen` skips automatic dependency synchronization. The VM already has
  the required local sources.
- `--deny-warn` treats compiler warnings as errors.
- `--release` builds with release optimizations.
- `--target native` compiles for the guest CPU.

```text
Total tests: 3, passed: 3, failed: 0.
```

These are **three test blocks**. Two check 10 secp256k1 and 6 P-256 examples
using arbitrary-precision integers (BigInt). They compare SHA-256 digests,
public key encodings, deterministic [RFC 6979](https://www.rfc-editor.org/rfc/rfc6979.html)
signatures and rules for accepting the `s` component. The third checks
elliptic-curve point arithmetic. RFC 6979 specifies how to derive the
per-signature secret (nonce) deterministically, so a fixed key and message
can be checked against exact expected values of `r` and `s`.
The expected values are embedded in the test source. This step runs no
live comparison with other libraries.

</details>

## 3. Verify one signature

Still in the **guest**, compare Silverfire with the BigInt reference on the
same [`k1-rfc-seed-sample` vector](frozen-corpus.json#L75). A **test vector**
pairs specific inputs with an expected answer. Here the inputs are a public
key, the SHA-256 digest of the literal ASCII message `sample` (no trailing
newline) and a signature consisting of two integers, `r` and `s`.
Moon builds the native runner once. The remaining checks reuse that
executable, which has an `.exe` suffix even on Linux.

```bash
moon -C bench/mbt run --frozen --deny-warn --release --target native native_runner \
  -- --core-verify-k1 1
runner=bench/mbt/_build/native/release/build/hoskinson/ecdsa_bench/native_runner/native_runner.exe
"$runner" --core-verify-k1 1 tampered
"$runner" --naive-verify-k1 1
"$runner" --naive-verify-k1 1 tampered
```

Read the four numbers as **counts of accepted signatures**. Expect
**`1`, `0`, `1`, `0`** in order. A successful process exit tells you the
runner finished. Both acceptance and rejection can exit successfully.

<details>
<summary>moon run with --core-verify-k1 — verify the original digest with Silverfire</summary>

`-C bench/mbt` selects the benchmark module. `run` builds and executes
[`native_runner`](bench/mbt/native_runner/main.mbt) with the frozen,
warnings-as-errors, native release settings from step 2. The standalone
`--` passes everything after it to the executable. `--core-verify-k1`
selects Silverfire's secp256k1 verifier. `1` is the positive repetition count.

```text
1
```

The verifier accepted the signature once. The runner decodes the key and
prepares the digest, `r` and `s` before calling the verification core. It
requires **low-S**, a convention that accepts only the lower of the two
equivalent forms of the signature's `s` component.

</details>

<details>
<summary>--core-verify-k1 1 tampered — change only the digest</summary>

`tampered` replaces the digest ending in `d1bf` with one ending in `d1c0`.
The public key, signature and single repetition stay the same.

```text
0
```

Zero acceptances is the expected result. The original signature did not
verify against the substituted digest.

</details>

<details>
<summary>--naive-verify-k1 1 — verify with the reference implementation</summary>

`--naive-verify-k1` selects the separate
[BigInt verifier](reference/ecdsa.mbt#L231) inside the same executable.
It uses the original digest, the same low-S rule and one repetition.

```text
1
```

The reference agrees with Silverfire on the positive case.

</details>

<details>
<summary>--naive-verify-k1 1 tampered — repeat the negative case</summary>

The final argument selects the same replacement digest, now for one
reference verification.

```text
0
```

Both verifiers rejected the changed input. If the results disagree, check
the [inputs and verification paths](#7-inspect-the-ecdsa-tests-and-implementation)
before interpreting timings.

</details>

For a quick comparison of elapsed time only, run both commands in the same
shell and compare the `real` values. Each timing includes process startup,
input preparation and 20 verifications of the original signature. These
commands do not measure memory usage, disk space, disk I/O or CPU cache misses.

```bash
time "$runner" --core-verify-k1 20
time "$runner" --naive-verify-k1 20
```

<details>
<summary>Sample elapsed times for Silverfire and the BigInt reference</summary>

Silverfire verified the same signature 20 times in about 3 ms on this run.

```text
20

real    0m0.003s
user    0m0.003s
sys     0m0.000s
```

The BigInt reference took about 271 ms for the same 20 checks.

```text
20

real    0m0.271s
user    0m0.269s
sys     0m0.001s
```

Short process timings are sensitive to startup, timer resolution and VM
scheduling. Use the batched measurements below for timing comparisons.

</details>

## 4. Cross-check signatures and measure performance

### Check interoperability

In the **guest**, have Silverfire sign and other implementations verify,
then swap roles. Expect `verdict=PASS` and `mismatches=0`.

```bash
make -C cag31_interop run COUNT=2
```

<details>
<summary>make run — exchange signatures in both directions</summary>

`make -C cag31_interop` reads that directory's [Makefile](cag31_interop/Makefile).
The `run` target builds C and MoonBit programs and launches a
[Node.js coordinator](cag31_interop/cag31_runner.mjs). `COUNT=2` sets two
generated cases per curve. Omitting it selects 1,000 per curve.

An **oracle** here is another implementation used for comparison. The four
peers are OpenSSL, libgcrypt, Nettle (Hogweed on P-256, with GMP arithmetic
on secp256k1) and Node.js `node:crypto`. Node uses OpenSSL internally, so
these peers share some code.

```text
CAG31_INTEROP verdict=PASS cross_verifications=32 tamper_kills=32/32 mismatches=0 receipt=.../cag31-multi-oracle-receipt.json
```

- `32` counts 2 inputs × 2 curves × 4 peers × 2 directions. One case can
  check multiple signature encodings.
- `32/32` means all the corresponding altered cases were rejected.
  `mismatches=0` means no unexpected verification results.
- The **receipt** is the detailed JSON record at
  `cag31_interop/_build/cag31-multi-oracle-receipt.json`. The verdict
  concerns cross-verification and rejection. Two signers can produce
  different valid signatures. The report records deterministic signature
  comparisons separately.

</details>

### Measure native performance

The native runner measures signing and verification and checks two
[Project Wycheproof](https://github.com/C2SP/wycheproof) suites. A suite
is a collection of published cryptographic test vectors for one set of
rules. It includes valid signatures and inputs that should be rejected,
such as incorrectly encoded signatures. **A correct rejection counts as
a match.**

Create the guest report. Rerunning this block replaces `_build/native.json`.

```bash
mkdir -p _build
moon -C bench/mbt run --frozen --deny-warn --release --target native native_runner \
  > _build/native.json
```

<details>
<summary>moon run without runner arguments — save the full native benchmark</summary>

The module, package and build flags are the same as in step 3. With no
arguments after `native_runner`, its default mode runs self-checks, timings
and the corpus checks. The report goes to `_build/native.json` and errors
appear in the terminal. The beginning of the file looks like this.

```text
{
  "engine": "silverfire_native",
  "storage_provenance": {"mount_point": "/tmp", "filesystem": "tmpfs", ...},
  "self_check_checksum": 1305428567,
  ...
```

`engine` identifies the executable. `storage_provenance` describes the
storage used for the signing journal. In this sample `tmpfs` is memory
backed, so its timings cannot predict disk persistence costs. The checksum
summarizes fixed self-check outputs. Inspect the agreement counts separately.

</details>

Read the report with `jq`, a command-line tool that selects and formats
JSON data. The first command shows times per operation. The second shows
agreement and elapsed time per suite.

```bash
jq -r '.ops | {secp256k1_sign_ct, p256_sign_ct, secp256k1_verify, p256_verify} |
  to_entries[] | [.key, .value.batches, .value.median_us, .value.p95_us] | @tsv' _build/native.json
jq -r '.corpora | {wycheproof_k1_all, wycheproof_p256_all} |
  to_entries[] | [.key, .value.strict_matched, .value.vectors, .value.median_suite_ms] | @tsv' _build/native.json
```

<details>
<summary>jq on .ops — read the signing and verification timings</summary>

`-r` prints strings without JSON quotes. Inside the `jq` filter, `|` passes
each result to the next stage.
`.ops` selects the operations object, `{…}` keeps four named entries and
`to_entries[]` visits each name (`.key`) and measurement (`.value`).
The array `[…]` orders the fields and `@tsv` separates them with tabs.

```text
secp256k1_sign_ct   25   20.662077083333333   20.80465
p256_sign_ct        25   24.727075            25.240066666666667
secp256k1_verify    25   20.890531250000002   21.201862499999997
p256_verify         25   38.44439375          38.80701875
```

Read each row as **operation, batches, median µs/op, 95th percentile µs/op**.
After warmup, the runner divides each batch's elapsed time by its operation
count. The last two columns summarize those 25 batch averages. For example,
the median secp256k1 signing time here was about 20.66 microseconds.

- `_sign_ct` times the native signing kernel including signature encoding.
  The suffix refers to constant-time code. These averages cannot establish
  whether execution time is independent of secret data.
- `_sign_ct_custody_durable` in the same file measures the larger operation
  that manages the key, checks the signature it just made and writes a
  persistent record (the journal). The filesystem affects that cost.
- `_verify` includes decoding the public key and parsing the signature
  on every call. Step 3 prepares the inputs once.
- Compare repeated runs of the same operation under similar host loads.

</details>

<details>
<summary>jq on .corpora — interpret the Wycheproof results</summary>

The second filter uses the same tabular format on the two `_all` entries.
The columns are **suite, matching decisions, total vectors, median ms per
complete suite**.

```text
wycheproof_k1_all     464   464   5.154204
wycheproof_p256_all   484   484   9.521327
```

`strict_matched` comes from a separate pass comparing each acceptance or
rejection with the expected decision. The runner then times 25 passes.
Check that `strict_matched` equals `vectors` even when `status` is `ok`.

| Local suite | Expected acceptances | Expected rejections | Rule |
| --- | ---: | ---: | --- |
| [secp256k1 Bitcoin](wycheproof/ecdsa_secp256k1_sha256_bitcoin_test.json) | 162 | 302 | Strict DER and low-S |
| [P-256](wycheproof/ecdsa_secp256r1_sha256_test.json) | 174 | 310 | DER with high-S allowed |

**DER** (Distinguished Encoding Rules) specifies how to encode `r` and `s`
as a sequence of two integers. A verification **profile** specifies which
encoding and acceptance rules apply. Here the verifier receives a compressed
public key, SHA-256 digest and DER signature from
[generated fixtures](bench/mbt/wycheproof_corpus.mbt). The `_valid` rows
in the JSON are subsets of `_all`. The total is 948 distinct test cases.

</details>

Expect **464/464** matches for secp256k1 and **484/484** for P-256. A lower
count warrants checking the profile, fixtures and individual decisions
before comparing speeds.

### Compare implementations and targets (optional)

Allow a few minutes for the [full benchmark](bench/README.md). Once the
script succeeds, preview the results table and check the tool versions
in the JSON receipt.

```bash
bash bench/run_bench.sh
head -n 25 bench/_build/benchmark-table.md
jq '.provenance.toolchain' bench/_build/ecdsa-benchmarks.json
```

<details>
<summary>bash bench/run_bench.sh — build and compare the engines</summary>

[The driver script](bench/run_bench.sh) regenerates
the shared MoonBit and C fixtures from the two local Wycheproof JSON files,
builds the C harness and compiles Silverfire for native, WebAssembly
(`wasm`), WebAssembly with garbage collection (`wasm-gc`) and JavaScript
(`js`). Node.js coordinates the timings and cross-checks. The other engines
are the four peers above plus libsecp256k1 when available.

```text
[1/4] Regenerating Wycheproof v1 shared fixtures (zero Python)...
...
[4/4] Running full 9-engine benchmark & Matt Corallo cross-verification suite...
fatal: not a git repository (or any of the parent directories): .git
fatal: not a git repository (or any of the parent directories): .git
{
  "receipt": ".../bench/_build/ecdsa-benchmarks.json",
  "receipt_sha256": "3e303757e2f0...",
  "table": ".../bench/_build/benchmark-table.md",
  "table_sha256": "ada757ca915b..."
}
```

The guest omits `.git`, so two Git metadata queries can print those
diagnostics and the report records `tree_sha` as `unknown`. Check the
script's exit status and both output paths. The hashes identify the files
from this run and will vary with their contents. Record the host revision
separately when comparing runs.

</details>

<details>
<summary>How to read the benchmark table</summary>

```text
# Silverfire ECDSA Multi-Target Benchmark & Cross-Implementation Interop Report
...
## 1. Single-Vector Throughput (Median µs/op, p95, ops/sec)
...
| Operation | Silverfire `native` | Silverfire `wasm-gc` | Silverfire `wasm` | ...
...
| `secp256k1_sign_ct` | ... | `unsupported_custody_policy` | ...
```

Read across a row for one operation. Lower µs/op means less time and
higher ops/sec means more work per second. Silverfire disables custody
signing on the Wasm and JS targets. `unsupported_custody_policy` means no
signing time was measured there.

Compare the work inside each timer. For instance, several peers reuse
decoded public keys and Node hashes the message during verification.
See [the benchmark's methodology notes](bench/run_bench.mjs#L1116).

</details>

<details>
<summary>jq on .provenance.toolchain — check the versions actually used</summary>

The filter selects the `toolchain` object inside `provenance` from the
full JSON receipt. The default output preserves JSON types and quotes.

```json
{
  "moon": "moon 0.1.20261218 (6ec65ea 2026-12-18)",
  "moonc": "v1.0.0-rc3+59b6157b9 (2026-12-22)",
  "clang": "Ubuntu clang version 21.1.8 (6ubuntu1)",
  "node": "v22.22.1",
  "libsecp256k1": "0.7.0",
  "openssl": "OpenSSL 3.5.5 27 Jan 2026",
  "libgcrypt": "1.12.0",
  "nettle": "3.10"
}
```

The first four entries identify the build tools and JavaScript runtime.
The remaining entries identify the comparison libraries. Use these versions
when reporting results because some Markdown column headings are hard-coded.

</details>

## 5. Check the scope of the proofs

In the **guest**, check two proof targets under two integer models. This
block runs from the repository root, stops at the first failure and returns
you to the example directory. Look for **two passing targets per invocation**
and check the goal counts as well.

```bash
(
  set -e
  cd ~/selune
  ./bin/selune prove -j 4 libs/crypto_proof_kernels crypto
  ./bin/selune prove -j 4 --machine-int libs/crypto_proof_kernels crypto
)
```

<details>
<summary>selune prove -j 4 — check the default proof model</summary>

[`./bin/selune`](../../../bin/selune) is the repository's CLI. `prove`
invokes MoonBit's prover. A contract describes conditions that a function
assumes or guarantees. MoonBit generates logical obligations (goals) for
these claims. Why3 coordinates automated solvers such as Z3 and cvc5.
`-j 4` allows four parallel jobs.

`libs/crypto_proof_kernels` names a package directly. `crypto` is the
CLI's alias for `proofs/crypto`.

```text
hoskinson/agentic_crypto_proof_kernels
  Succeeded: 15 goals proved
[selune] [PASS] Proof target libs/crypto_proof_kernels
hoskinson/selune_crypto_proofs
  Succeeded: 48 goals proved
[selune] [PASS] Proof target proofs/crypto
[selune] Proof summary: 2 passed, 0 failed (total 2).
```

The 15 goals cover [helpers used by the implementation](../../../libs/crypto_proof_kernels/kernels.mbt),
including bounds on DER reads and signing retries. The 48 are for a
[separate crypto proof package](../../../proofs/crypto/) that includes
[ECDSA arithmetic and guard contracts](../../../proofs/crypto/ecdsa_kernels.mbt).
The summary counts packages. The 48 goals span more than ECDSA.

</details>

<details>
<summary>selune prove --machine-int — repeat with machine-integer semantics</summary>

`--machine-int` selects MoonBit's machine-integer *prelude*, the definitions
and rules the prover uses to model fixed-width integer operations. The
targets and job count stay the same. Check the prelude line to confirm
which model ran.

```text
[selune] Using machine-int proof prelude: .../lib/prelude_proof_machine_int
...
  Succeeded: 15 goals proved
...
  Succeeded: 48 goals proved
...
[selune] Proof summary: 2 passed, 0 failed (total 2).
```

Both targets passed again on this revision. Running the same contracts
under two models does not double the number of functions covered.
A timeout, missing solver or unresolved goal leaves a gap in the evidence.

</details>

The [Lean reference project's refinement ladder](../../../formal/ecdsa_ref/README.md#refinement-ladder)
lists open steps in showing that the optimized code implements the
mathematical reference. Neither command above runs Lean or proves that
equivalence.

## 6. Leave the VM

Leave the SSH session in the **guest**. The VM keeps running.

```bash
exit
```

Run the remaining commands on the **host** in `examples/oracles/ecdsa`.

### Save a report (optional)

The VM [syncs files one way](https://developer.hashicorp.com/vagrant/docs/synced-folders/rsync),
from host to guest. To keep the native report from step 4, copy it back
**while the VM is running**. This overwrites `_build/native.json` on the
host. Choose a different destination to keep a previous report.

```bash
mkdir -p _build
vagrant ssh -c 'cat ~/selune/examples/oracles/ecdsa/_build/native.json' > _build/native.json
```

<details>
<summary>vagrant ssh -c — stream the guest file to the host</summary>

`-c` runs one command in the guest. The host saves its output to the local
`_build/native.json`. Check that the file starts with the same
`"engine": "silverfire_native"` entry as in step 4. A failed transfer can
leave an empty file.

To export the comparison report, use `bench/_build/ecdsa-benchmarks.json`
in place of `_build/native.json` in the guest path and choose a different
host filename.

</details>

### Refresh a running guest

Use these **host** commands after editing the host copy. Sync first.
Reprovision if the toolchain lock changed or an installation failed.

```bash
vagrant rsync
vagrant provision
```

<details>
<summary>vagrant rsync — send selected host changes to the VM</summary>

`rsync` repeats the copy specified in the Vagrantfile. It excludes
`_build`, `.git` and the host's caches. The configured `--delete` can
remove guest-only files from synchronized paths. Keep source edits on the host.

```text
==> default: Rsyncing folder: ... => /home/vagrant/selune
```

The arrow shows the copy direction. Rebuild the guest executable before
using it to evaluate a code change.

</details>

<details>
<summary>vagrant provision — repeat installation and the smoke tests</summary>

`provision` reruns the setup scripts on the running VM. A changed
`toolchain.lock` selects a new tools directory.

```text
==> default: Running provisioner: shell...
    default: Total tests: 3, passed: 3, failed: 0.
```

The reference tests completed again. Reload `~/selune-env` as in step 2
if the toolchain changed.

</details>

### Stop, resume or delete

To stop the VM and retain its disk, run

```bash
vagrant halt
```

<details>
<summary>vagrant halt — shut down the guest</summary>

`halt` asks the guest OS to shut down. Wait for the command to finish.

```text
==> default: Attempting graceful shutdown of VM...
```

This announces the shutdown request. On successful completion the VM is
off and its disk is available for the next boot.

</details>

To resume later, run the following and repeat the guest setup in step 2.

```bash
vagrant up
vagrant ssh
```

<details>
<summary>vagrant up — restart the existing VM</summary>

Vagrant remembers the provider and normally skips installation on an
already provisioned machine.

```text
==> default: Machine booted and ready!
==> default: Machine already provisioned. ...
```

The existing disk is back in use. Vagrant can sync sources again at boot.

</details>

<details>
<summary>vagrant ssh — reconnect</summary>

`ssh` opens a fresh interactive session on that machine.

```text
vagrant@selune-ecdsa:~$
```

The prompt starts in the guest home directory. Shell variables from a
previous session are gone. Leave SSH before running further host commands.

</details>

**Optional and destructive.** Once you have exported everything you need,
you can delete the VM from the host.

```bash
vagrant destroy
```

<details>
<summary>vagrant destroy — delete the VM and guest-only results</summary>

`destroy` asks for confirmation before removing the VM and its disk.

```text
    default: Are you sure you want to destroy the 'default' VM? [y/N]
```

Press Enter to cancel. Answering `y` deletes the guest, including unexported
results. The host checkout and files you exported remain.

</details>

## 7. Inspect the ECDSA tests and implementation

Use this section to trace a test by hand, from the input bytes through
the verifier to the result the runner prints. If you want to add or
modify a test case, this walkthrough helps you locate the test data and
the code that decides whether the case passes. After editing on the **host**,
[sync your changes to the guest](#refresh-a-running-guest), rebuild and
rerun the test to compare the actual result with the one you expected.

### Trace one result from input to implementation

Why do both verifiers accept the original signature and reject it when
you change the digest? Trace the four [step 3 results](#3-verify-one-signature)
in your **host** checkout. Open the repository root in your editor and run
the commands below from `examples/oracles/ecdsa`. You can leave the VM
off unless you want to rerun step 3 in the guest.

**1. Identify the exact message.** Open
[`frozen-corpus.json`](frozen-corpus.json#L75) and find the entry with
`"id": "k1-rfc-seed-sample"` under `secp256k1`. Several entries use the
same message with different keys. The field `"msg_ascii": "sample"`
contains the message itself. **You don't need to create or open a file
named `sample`.** Hash just the six ASCII bytes of `sample` (hex
`73 61 6d 70 6c 65`), without quotes or a trailing newline.

Record your checkout's revision and reproduce the digest.

```bash
git rev-parse --short HEAD
printf '%s' 'sample' | sha256sum
```

Compare the digest with `sha256_hex` in that entry. All 64 hexadecimal
digits should match.

<details>
<summary>Expected digest and example host revision</summary>

```text
d2458558
af2bdbe1aa9b6ec1e2ade1d694f41fc71a831d0268e9891562113d8a62add1bf  -
```

The first line identifies the host commit. Yours may differ. Keep it and
a note of any local edits with the benchmark receipt because the guest
copy omits Git metadata.

If the digest differs, check for a trailing newline, extra spaces or
quotes in the message. The verifier in step 3 takes the 32 digest bytes
directly. Hashing them again would change the input.

</details>

**2. Match the vector to the executable.** Open
[`bench_core.mbt`](bench/mbt/bench_core.mbt#L43) beside the JSON entry.
Compare the complete hex strings in each row.

| Input | Field in `k1-rfc-seed-sample` | Constant in `bench_core.mbt` |
| --- | --- | --- |
| Compressed public key | `pub_compressed_hex` | [`k1_pub_comp`](bench/mbt/bench_core.mbt#L43) |
| SHA-256 digest | `sha256_hex` | [`k1_digest`](bench/mbt/bench_core.mbt#L48) |
| Signature component `r` | `r_hex` | [`k1_expected_r_hex`](bench/mbt/bench_core.mbt#L58) |
| Low-S signature component `s` | `s_low_hex` | [`k1_expected_s_low_hex`](bench/mbt/bench_core.mbt#L61) |

The runner compiles these four constants into the executable. Editing
the JSON alone leaves step 3 unchanged. Both verifiers receive `r` and
`s` separately, so this check does not exercise DER signature parsing.

**3. Trace the four verification results.** In
[`main.mbt`](bench/mbt/native_runner/main.mbt#L1316), find `let digest_bytes`.
Without `tampered`, the runner uses `@bench.k1_digest`. With `tampered`,
it substitutes a digest whose last byte is `c0` instead of `bf`. The
public key and both signature components stay fixed.

| Step 3 command arguments | Digest ending | Expected count | Where to follow the decision |
| --- | --- | ---: | --- |
| `--core-verify-k1 1` | `d1bf` | 1 | [Silverfire loop](bench/mbt/native_runner/main.mbt#L1350) |
| `--core-verify-k1 1 tampered` | `d1c0` | 0 | [Silverfire loop](bench/mbt/native_runner/main.mbt#L1350) |
| `--naive-verify-k1 1` | `d1bf` | 1 | [BigInt loop](bench/mbt/native_runner/main.mbt#L1325) |
| `--naive-verify-k1 1 tampered` | `d1c0` | 0 | [BigInt loop](bench/mbt/native_runner/main.mbt#L1325) |

Each command makes one attempt. The loop increments its counter only
when verification succeeds. A printed `0` is the expected rejection for
the substituted digest. Both outcomes can have a successful exit status.

<details>
<summary>Follow the two verification functions and the low-S checks</summary>

The [runner's imports](bench/mbt/native_runner/moon.pkg#L5) define the
package names you see in the code. `@bench` supplies the inputs, `@ecdsa`
selects Silverfire and `@ref` selects the reference. [`moon.work`](bench/mbt/moon.work)
lists the local directories that contain these modules.

- **Silverfire.** The [runner](bench/mbt/native_runner/main.mbt#L1340)
  decodes the public key, wraps the digest in `Digest32` and converts
  `r` and `s` to secp256k1 scalars.
  [`verify_core_secp256k1`](../../../libs/crypto_ecdsa/verify.mbt#L748)
  rejects zero components and, under `StrictLowS`, a high `s`. It then
  calls `verify_core_secp256k1_fast`. The runner calls `.is_valid()` on
  the result and increments `valid` if true.
- **BigInt reference.** The [runner](bench/mbt/native_runner/main.mbt#L1325)
  reads the digest as a big-endian integer `z_ref`.
  [`verify_z_ref`](reference/ecdsa.mbt#L231) checks the public point,
  the ranges of `r` and `s` and the low-S rule. At the end, find
  `mod_pos(rx, curve.n) == r`. This compares the computed point's
  x-coordinate modulo the group order with the signature's `r`.
  A true result increments `valid_ref`.

To see where the digest matters, compare [the reference calculation](reference/ecdsa.mbt#L252)
with [Silverfire's portable calculation](../../../libs/crypto_ecdsa/verify.mbt#L641).
Both compute `u1` from the digest and `u2` from `r`, using the same
inverse of `s`. For this pair of inputs, changing the digest changes
`u1` and the resulting point. The final x-coordinate check fails for
the substituted digest.

</details>

<details>
<summary>Follow Silverfire from MoonBit to C and the x86-64 implementation</summary>

1. In [`moon.pkg`](../../../libs/crypto_ecdsa/moon.pkg#L56), find the
   `native` entry for `verify_native.mbt`. Open
   [`verify_core_secp256k1_fast`](../../../libs/crypto_ecdsa/verify_native.mbt#L59)
   and find the call that assigns `rc`, the return code.
2. The [foreign function declaration](../../../libs/crypto_ecdsa/verify_native.mbt#L11)
   maps `ffi_ecdsa_sfj_k1_verify` to the C function
   [`sfj_mbt_k1_verify_ecdsa`](../../../libs/crypto_curve/sfj_pub_stub.c#L52).
   Follow its return statement to
   [`sfj_k1_pub_verify_ecdsa_limbs`](../../../libs/crypto_jasmin/csrc/sf_jasmin_pub_bridge.c#L211).
3. On x86-64, [the CPU check](../../../libs/crypto_jasmin/csrc/sf_jasmin_pub_bridge.c#L66)
   looks for the ADX and BMI2 instruction sets. If both are available,
   the C code calls the routine defined in Jasmin as
   [`sfj_k1_verify_ecdsa_x86`](../../../libs/crypto_jasmin/jazz/x86_64/secp256k1_point_pub.jazz#L1838).
   Otherwise it returns `-1`.
4. Back in MoonBit, read [`match rc`](../../../libs/crypto_ecdsa/verify.mbt#L683).
   Here `0` means valid and `1` means invalid. Codes `-1`, `2` and `3` invoke
   [portable verification](../../../libs/crypto_ecdsa/verify.mbt#L633).
   An unrecognized code always leads to rejection.

The C return code and the printed count have different meanings. A native
return code of `0` yields a printed count of `1` for one attempt. Portable
verification can produce the same count. Step 3 alone cannot tell you
which implementation ran inside Silverfire.

</details>

### Check the other results against the source

You can follow each example in the source alone. If you [exported the
native report](#save-a-report-optional), open `_build/native.json` on the
host alongside the Wycheproof and signing examples.

<details>
<summary>Interoperability — why does COUNT=2 give 32 cross-verifications?</summary>

The [Makefile](cag31_interop/Makefile#L26) passes `COUNT` to the coordinator
as `--count`. In [`cag31_runner.mjs`](cag31_interop/cag31_runner.mjs#L312),
find the two curves and the three C libraries. Node.js is the
[fourth peer](cag31_interop/cag31_runner.mjs#L383). For each curve,
[Silverfire signs first](cag31_interop/cag31_runner.mjs#L333), then
[the peers sign](cag31_interop/cag31_runner.mjs#L404).

That gives 2 cases × 2 curves × 4 peers × 2 directions = 32 checks.
The [coordinator writes the totals](cag31_interop/cag31_runner.mjs#L542)
to a separate guest file, `cag31_interop/_build/cag31-multi-oracle-receipt.json`,
relative to the example directory. In `counts`, expect
`total_cross_verifications`, `total_tamper_checks` and `total_tamper_kills`
to equal 32 and `mismatches` to equal zero.

</details>

<details>
<summary>Wycheproof — why can a rejected signature count as a match?</summary>

1. Compare [cases 1 and 2 in the Bitcoin suite](wycheproof/ecdsa_secp256k1_sha256_bitcoin_test.json#L141).
   Look for `tcId`, `msg`, `sig` and `result`. Both cases share the
   group's public key and the same message. Case 1 has high S and expects
   `invalid`. Case 2 has low S and expects `valid`.
2. In [`loadSuite`](bench/gen_wycheproof_fixtures.mjs#L54), find where the
   generator compresses the key, hashes the decoded message bytes and
   reads the DER signature from `sig`. The [generator packs the cases](bench/gen_wycheproof_fixtures.mjs#L98)
   in order without their IDs. The [MoonBit fixture reader](bench/mbt/wycheproof_corpus.mbt#L5114)
   puts these first two cases at indices 0 and 1 of `wp_k1_all`, with
   `expected_valid` set to `false` and `true`, respectively.
3. In [`run_wycheproof_k1_all`](bench/mbt/bench_core.mbt#L210), find
   `ok == c.expected_valid`. The [Bitcoin verifier](../../../libs/crypto_ecdsa/verify.mbt#L1134)
   rejects high S. The expected results are `false == false` for case 1
   and `true == true` for case 2. Each adds one to `matched`.

The [native runner](bench/mbt/native_runner/main.mbt#L138) saves the count
from one untimed pass as `strict_matched`. Compare it with `vectors` in
`.corpora.wycheproof_k1_all`. For [P-256](bench/mbt/bench_core.mbt#L240),
check the [`DerP256` branch](../../../libs/crypto_ecdsa/verify.mbt#L1329)
before interpreting a high-S case. That profile allows high S.

</details>

<details>
<summary>Signing time — which operations are inside each timer?</summary>

In the native report, compare these two entries under `.ops`. In each
linked loop, read from `let t0 = now_ns()` to `let dt_ns = now_ns() - t0`.

- [`secp256k1_sign_ct`](bench/mbt/native_runner/main.mbt#L669) calls
  [`sign_vault_kernel_once`](bench/mbt/native_runner/main.mbt#L541).
  It signs through a [C wrapper](../../../libs/crypto_ecdsa/ecdsa_vault_stub.c#L191)
  and the [native vault](../../../libs/crypto_ffi/csrc/mbcrypto.c#L8098),
  then encodes the signature as DER.
- [`secp256k1_sign_ct_custody_durable`](bench/mbt/native_runner/main.mbt#L967)
  prepares the signer and one-use permissions before the timer starts.
  Inside the loop, [`sign_prehashed`](../../../libs/crypto_ecdsa/sign.mbt#L5036)
  calls the signing code that [records a pending attempt](../../../libs/crypto_ecdsa/sign.mbt#L4162),
  [signs](../../../libs/crypto_ecdsa/sign.mbt#L4756),
  [checks the signature against the stored public key](../../../libs/crypto_ecdsa/sign.mbt#L4815)
  and [records the completed operation](../../../libs/crypto_ecdsa/sign.mbt#L4212).

Check `includes_self_verify_and_journal` in each entry. Expect `false` for
the kernel and `true` for custody. The difference in `median_us` includes
several operations, so it cannot isolate the cost of a journal write.

</details>

<details>
<summary>Proof coverage — which signing attempts does the retry limit allow?</summary>

Open [`rfc6979_retry_allowed`](../../../libs/crypto_proof_kernels/kernels.mbt#L136).
In `proof_ensure`, `ok` is the Boolean result. For
`0 <= max_retries < 2147483647`, the function allows indices from zero
through `max_retries`, inclusive. For example, with a limit of 2 the
predicate allows indices 0, 1 and 2 and rejects 3.

Now open the [signer's loop](../../../libs/crypto_ecdsa/sign.mbt#L4725).
Index 0 is the first attempt. The [retry branch](../../../libs/crypto_ecdsa/sign.mbt#L4778)
increments the index before the loop tests it again. The `while` condition
calls the exact helper in the [step 5 proof target](#5-check-the-scope-of-the-proofs).
Its contract covers the decision to allow an index. Correctness of the
whole loop and of the resulting signature remain separate claims.

</details>

If a result differs, record the command, revision, build target, case ID
and expected and observed results. For a verification mismatch, compare
the exact key, digest and signature bytes first. Then check whether each
API expects a message or a digest, how it encodes the signature and which
low-S rule it applies.

## 8. Plan an evaluation of another cryptographic construction

Start with the question you want the experiment to answer. For example,
does the implementation reproduce published outputs, exchange data with
another library, or meet a time or memory budget on a particular machine?
Each question calls for different evidence. Use these steps to plan what
to build, what to measure and which conclusions the results can support.

1. **Define the claim.** Name the specification, version, parameter set
   and operations you will evaluate. Specify the exact inputs, encodings,
   outputs and error behavior. Decide in advance what would count as a
   pass for each operation.
2. **Plan the test environment.** Identify the implementation and the
   functions the runner will call. Choose the build targets, tools and
   dependencies. Decide how to reproduce the build and confirm which
   code runs on each target.
3. **Select reference cases.** Start with published test vectors and keep
   their source and case IDs. Use only publicly known test keys. Compare
   deterministic outputs byte for byte. If fresh randomness can change
   the output, specify what must still hold. For example, each randomized
   signature must verify against the original message and public key.
4. **Cover boundary cases and failures.** Vary one input at a time and
   write down the expected outcome. An empty message may be valid for
   a hash function, while a truncated authentication tag may require
   rejection. Use the rules of the selected specification.
5. **Cross-check implementations.** Find another implementation of the
   same variant and check whether the two share code. Compare deterministic
   outputs on common inputs. For paired operations such as encryption and
   decryption, exchange results in both directions. If no compatible peer
   is available, mark interoperability as untested.
6. **Define the measurements.** Select the operations, input sizes,
   metrics and units. Specify what each measurement includes, such as
   setup, parsing or storage. For timings, plan warmup and repeated
   batches. Measure memory or I/O separately if they matter to the claim.
7. **Scope the formal checks.** State a precise contract for each property
   you want to prove. Identify the function it covers, where the runner
   calls it and which assumptions it relies on. If the proof concerns a
   separate model, explain what connects it to the implementation.
8. **Record the evidence.** Keep the revision, build settings, tool
   versions, commands and input identifiers with each run. Report test
   outcomes, interoperability results, measurements and proof results
   separately. Identify claims that remain open and why.

### 8.1. Example with a verifiable random function (VRF)

A VRF produces a pseudorandom output and a proof that lets anyone with
the public key check the output for a given input. The VRF proof is a
sequence of bytes passed to the verifier. A formal proof, such as the
one proposed for the decoder below, establishes a property of the code.

The ECDSA runner has no VRF mode. The following plan applies the eight
steps above to a future experiment.

1. **Define the claim.** Evaluate proof generation and verification for
   [RFC 9381's `ECVRF-P256-SHA256-TAI` suite](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.5)
   (suite byte `0x01`). TAI means *try and increment*, the method for
   mapping an input to a curve point. Require the published proof bytes
   and, on successful verification, the published output bytes. Specify
   the [`validate_key` setting](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.3).
2. **Plan the test environment.** Select a P-256 VRF implementation and
   write a runner with separate calls to [`ECVRF_prove`](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.1)
   and [`ECVRF_verify`](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.3).
   For the native guest build, trace those calls to the selected suite.
   Check the byte after the suite byte in the hash inputs. It is `0x01`
   for [mapping the input to the curve](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.4.1.1)
   and `0x03` for [deriving the output from the proof](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.2).
3. **Select reference cases.** Start with [Example 10 in Appendix B.1](https://www.rfc-editor.org/rfc/rfc9381.html#appendix-B.1).
   Decode the hexadecimal fields into bytes. Generate a proof using the
   published test secret key `SK` and input `alpha`, the six ASCII bytes
   of `sample` (`73616d706c65` in hex). Pass those bytes directly, without
   hashing them first. Compare the proof byte for byte with `pi`. Verify
   it with the public key `PK` and the same `alpha`. Require `VALID` and
   the exact 32 bytes of `beta`. Repeat with Examples 11 and 12 using
   each example's own inputs and expected results.
4. **Cover boundary cases and failures.** Start each case from Example 10
   and change just one input. Substitute `test` from Example 11 for
   `sample`, substitute the public key from Example 12, or drop the last
   byte of `pi`. Expect `INVALID` for each case. Only use `beta` after
   successful verification.
5. **Cross-check implementations.** Choose a second implementation of
   the same suite. Record any shared P-256 library. Have each implementation
   verify the other's proofs for Examples 10–12 and compare each returned
   `beta` with the corresponding RFC value.
6. **Define the measurements.** Time proof generation and verification
   separately in microseconds per operation. After warmup, compare the
   median and 95th percentile of repeated batch averages. Use the same
   inputs and record whether each timer includes decoding and mapping
   the input to a curve point.
7. **Scope the formal checks.** For example, a contract for the
   [proof decoder](https://www.rfc-editor.org/rfc/rfc9381.html#section-5.4.4)
   could require rejection of any proof whose length differs from 81 bytes
   (33 for the point, 16 for the challenge and 32 for the response).
   Link the contract to the decoder the verifier calls and document its
   assumptions. VRF uniqueness and pseudorandomness require
   [separate security arguments](https://www.rfc-editor.org/rfc/rfc9381.html#section-3).
8. **Record the evidence.** Alongside the build and run details, save the
   suite, key validation setting, RFC example number and any input change.
   Record whether `pi` matched, the verification decision and, for valid
   proofs, whether `beta` matched. Keep the two implementations' exchange
   results, timing summaries and decoder proof status separate.

<details>
<summary>VM setup for the VRF example in step 2 above</summary>

If you put the new runner in `examples/oracles/vrf/`, edit the
[Vagrantfile's rsync rules](Vagrantfile#L21) on the **host**. Add
`--include=/examples/oracles/vrf/***` before `--exclude=*` and include
any new library directories the existing rules miss. Add any missing
dependencies to the [guest provisioner](Vagrantfile#L37), then
[refresh the guest](#refresh-a-running-guest). Check that the runner's
sources appear under `~/selune/examples/oracles/vrf/` in the **guest**.

</details>
