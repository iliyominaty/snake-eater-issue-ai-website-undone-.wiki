# ROSHD TRANSFER v0.8 — Architecture Review, Resume Integrity Bug, Debugging Guide, and Remediation Plan

**Technical report | Source-based assessment | 18 November 2026**

> **Scope and evidence statement.** This report examines the source code and bundled validation materials in `ROSHD_TRANSFER_v0.8_Resumable_Portable(1).zip`. The central CRC32/resume integrity failure is a demonstrable logic bug and was reproduced in an isolated Python calculation; that reproduction does **not** execute the Windows binary. Other items are source-confirmed design deficiencies or potential runtime failures. The included native `.exe` files have **not** been run on physical Windows 7/10 computers for this report. No live exploit or real-world intrusion is claimed.

**Reproducibility fingerprints**

- Original ZIP SHA-256: `ba711f97e04a1fb4e9db669ece0fbfca1768c854864b125609679d4ba65c8db0`
- `source/roshd_native.c` SHA-256: `e2dddcb827705efe4768370899a751e5642d187b157c8e4f1ee327f1ea63c567`
- Line numbers refer to the unmodified `source/roshd_native.c` and `source/build_native.sh` in that archive.

## 1. What the program is supposed to do

ROSHD TRANSFER is a **portable, peer-to-peer LAN file-transfer application** for small groups of Windows PCs, including Windows 7 and Windows 10, in 32-bit and 64-bit configurations. Its design goals are to transfer files directly between computers on the same wired or Wi-Fi network, discover peers without shared network folders, avoid a central server, preview and queue files, ask the receiving user for approval, and survive interrupted transfers without starting every file from byte zero. The intended runtime artifact is a directly launchable Windows GUI executable—not a service that requires the user to launch a command prompt or Python interpreter.

The v0.8 README identifies two versions, `ROSHD-Transfer-x86.exe` and `ROSHD-Transfer-x64.exe`, and states that **both peers must run v0.8** because the older v0.7 wire protocol is incompatible. It explicitly warns that traffic is **not encrypted** and should be used only on trusted private LANs.

## 2. The actual programming language and overall architecture

The runtime is written in **native C**, using **Win32/Win64 APIs, Winsock TCP/UDP, Windows threads, GDI/GDI+**, and a custom block compressor. It is **not** a Python backend, FastAPI service, SSH/SFTP server, Node.js server, or browser application. The `.py` files in the archive support the build process and automated tests; they are not runtime components. The examined program does not spawn CMD or Python as child processes in its ordinary execution path.

### Source and package layout

```text
ROSHD_TRANSFER_v0.8_Resumable_Portable/
├── ROSHD-Transfer-x86.exe             # Portable 32-bit Windows GUI
├── ROSHD-Transfer-x64.exe             # Portable 64-bit Windows GUI
├── SHA256.txt                         # Released-binary hashes
├── README_FA.txt                      # Usage and network notes
├── QA_REPORT.txt                      # Reported build/test scope
├── CHANGELOG_v0.8.txt                 # Version history
├── source/
│   ├── roshd_native.c                 # UI, discovery, sender, receiver, queue, storage
│   ├── fastpack.c / fastpack.h        # Per-block compression / decompression
│   ├── build_native.sh                # Cross-compilation script
│   ├── make_x86_imports.py            # Import-library build helper
│   ├── make_brand.py                  # Branding asset generator
│   └── *.def, *.res, logo_data.h      # Win32 imports, icon and assets
├── tests/
│   ├── verify_release.py              # PE layout and import checks
│   ├── test_resume_transfer.py        # Python loopback reference simulation
│   ├── test_repeat_transfer.py        # Static source-presence checks
│   ├── test_stream.py                 # Loopback / compression checks
│   ├── test_crc.c                     # CRC32 unit tests
│   └── test_fastpack.c                # Compression unit tests
└── assets/                             # Logo and application icon
```

### Execution and network data flow

```text
Windows user launches ROSHD-Transfer-x86/x64.exe
                |
          WinMain / Win32 GUI
                |
       Single-instance mutex
                |
        Winsock and workers
                |
      +---------+---------+
      |                   |
 UDP 48761 discovery    TCP 48762 listener
 (beacons + peer list)  (accepts file sessions)
      |                   ^
  peer selected           |
      |                   |
  in-memory send queue --> TCP sender --> receiving peer
                              |
                 header, approval, resume offset
                              |
                   1 MiB data frames, optional
                     compression and CRC32
                              |
                 receiver .roshd.part + .meta
                              |
                    file commit + .done marker
```

Relevant Win32 functions include `WinMain`, `CreateThread`, `CreateMutexW`, `WaitForSingleObject`, `CreateFileW`, `ReadFile`, `WriteFile`, `FlushFileBuffers`, `MoveFileW`, and `MessageBoxW`; relevant Winsock functions include `socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `recvfrom`, and `sendto`.

The discovery port is **UDP 48761** and the data-transfer port is **TCP 48762** (`README_FA.txt`; `roshd_native.c:783–804`). A discovery message contains a version-specific magic identifier and a claimed device name; it is not authenticated.

## 3. How the original application is built and tested

The shipped build script is a Unix-style shell script using Clang and LLD cross-compilation for Windows. It sets a machine-specific compiler location (`/usr/local/swift/usr/bin/clang`) and creates import libraries from Windows API `.def` files. It then produces the two portable executables. The essential source command, quoted exactly from `source/build_native.sh:178`, is:

```sh
"$CLANG" -target "$target" -fuse-ld=lld -O2 -nostdlib -fno-builtin -fno-stack-protector -mno-stack-arg-probe -Xlinker /subsystem:windows,6.01 -Wl,/entry:WinMain -Wl,/nodefaultlib -o "$OUT/ROSHD-Transfer-$arch.exe" roshd_native.c fastpack.c roshd_icon.res libs/$arch/*.lib
```

The script uses `target=x86_64-pc-windows-msvc` for x64 and `target=i686-pc-windows-msvc` for x86 (`build_native.sh:172–179`). On a correctly provisioned build host, the repository's entry command is:

```sh
cd ROSHD_TRANSFER_v0.8_Resumable_Portable/source
sh ./build_native.sh
```

**Important:** This is not a universally portable build command: the hard-coded compiler path, LLD, Python 3, import libraries, and associated tools must exist. The flags `-nostdlib` and `-fno-stack-protector` are project choices; the latter disables a common mitigation and should be reconsidered when hardening the build. A `6.01` PE subsystem target indicates the declared Windows 7 minimum; it does not itself prove successful execution on Windows 7.

The included automated test entry points are:

```sh
python3 tests/verify_release.py
python3 tests/test_repeat_transfer.py
python3 tests/test_resume_transfer.py
python3 tests/test_stream.py
# C tests require an available C compiler:
gcc -O2 tests/test_crc.c -o /tmp/roshd_crc_test && /tmp/roshd_crc_test
gcc -O2 tests/test_fastpack.c source/fastpack.c -o /tmp/roshd_fastpack_test && /tmp/roshd_fastpack_test
```

Run these from the package root on a suitably configured Unix build/test host. `verify_release.py` expects LLVM tools in the original build-host location. The `test_stream.py` script compiles a Unix shared library for its reference simulation. **Passing these tests does not establish that the native GUI handles a real Wi-Fi outage or cleanly terminates on Windows.** The bundled `QA_REPORT.txt` reports successful PE/import, compression, CRC, and simulated 400 MiB interruption/resume/final-ACK tests, while acknowledging that live Windows network and shutdown tests were not completed.

## 4. The most important confirmed bug: corrupted partial files may be accepted as valid after resume

**Severity: Critical for file integrity. Classification: Source-provable logic defect, independently reproduced as an isolated CRC-state calculation.**

### Intended behavior

1. A sender begins transferring a file.
2. The receiving machine writes received bytes to a temporary `.roshd.part` file.
3. A Wi-Fi interruption disconnects the transfer, but the partial file remains.
4. When the sender reconnects, the receiver reports the partial file length and a CRC32 state representing the bytes it already has.
5. The sender seeks to the reported offset and sends only the remaining bytes.
6. Both peers compare final CRC32 values; the receiver then renames the temporary file and reports success.

### Exact vulnerable logic

**Receiver: `source/roshd_native.c:738–740`**

```c
DWORD crc=0xFFFFFFFFUL;
if(!crcPrefix(out,copied,raw,&crc)){
    /* existing error handling */
}
BYTE yes='Y';
if(!sendAll(sock,&yes,1)||
   !sendAll(sock,&copied,sizeof(copied))||
   !sendAll(sock,&crc,sizeof(crc))){
    /* existing error handling */
}
```

*The excerpt above reformats the original statements and replaces existing error-handling bodies with comments for readability. The location and CRC-state transfer are unchanged.*

**Sender: `source/roshd_native.c:592–601`**

```c
UINT64 offset=0;
DWORD crc=0xFFFFFFFFUL;
if(!recvAll(sock,&offset,sizeof(offset))||
   !recvAll(sock,&crc,sizeof(crc))){
    /* existing error handling */
}
if(offset>(UINT64)size){
    /* existing error handling */
}
if(!seekFile(file,offset)){
    /* existing error handling */
}
/* The sender continues crcUpdate(crc, raw, got) on subsequent chunks. */
```

**Receiver's final acceptance: `source/roshd_native.c:755–759`**

```c
DWORD expectedCrc=0;
int crcMismatch=0;
if(ok){
    crc^=0xFFFFFFFFUL;
    if(!recvAll(sock,&expectedCrc,4))ok=0;
    else if(expectedCrc!=crc){ok=0;crcMismatch=1;}
}
```

### Root cause

The receiver's partial-file CRC state is **trusted as if it describes the sender's original bytes**, but the sender never verifies that the receiver's saved prefix actually matches the source prefix. If one saved byte is wrong, the receiver computes the CRC for `corrupted_prefix + valid_remaining_bytes`. The sender begins its own running CRC from the **receiver-provided corrupted-prefix state** and therefore computes the **same incorrect CRC**. Both peers agree, but the reconstructed file differs from the original. This is not merely the general fact that CRC32 is cryptographically weak; it is a more fundamental **trust-boundary and comparison-logic error**.

### Minimal safe reproduction (no network traffic)

Run the following with Python 3 on a test machine:

```python
import zlib

original_prefix = b"ABCDEFGH"
corrupted_prefix = b"ABXDEFGH"   # One altered byte in the receiver's saved prefix
remaining = b"-the-rest-of-the-file"

source_crc = zlib.crc32(original_prefix + remaining)
receiver_crc = zlib.crc32(corrupted_prefix + remaining)
sender_crc = zlib.crc32(remaining, zlib.crc32(corrupted_prefix))

print(f"source_crc={source_crc:08x}")
print(f"receiver_crc={receiver_crc:08x}")
print(f"sender_crc={sender_crc:08x}")
assert receiver_crc == sender_crc
assert sender_crc != source_crc
```

Observed output for this calculation:

```text
source_crc=6c056435
receiver_crc=43673429
sender_crc=43673429
```

The sender and receiver values match **each other**, while neither is the true source-file CRC. This demonstrates the defective CRC continuation logic. A further **native application regression test** should interrupt a transfer on two dedicated lab PCs, change one byte in the saved `.roshd.part` file while the program is stopped, resume, and verify that the application **rejects or repairs** the corrupted prefix instead of committing a false success. That native test remains to be performed.

### Correct repair

The implementation must derive integrity from a trustworthy representation of the **source data**, not from the receiver's claimed CRC state. A recommended design is:

1. Give each transfer a persistent unique `transfer_id` and bind it to an authenticated peer identity, source file size, source file hash, and protocol version.
2. The sender computes a **SHA-256 digest** of the source file; transport this expectation over an authenticated encrypted channel. If computing the hash up front is impractical, use a properly authenticated streaming manifest or validated per-chunk hashes.
3. On resume, verify the receiver's existing prefix against sender-originated chunk digests or a sender-computed prefix digest before trusting the offset. If verification fails, discard or truncate the bad portion and retransmit from the last verified checkpoint.
4. The sender must never accept a peer-supplied CRC state as independent proof of source-prefix integrity.
5. After receiving all bytes, the receiver calculates SHA-256 for the **actual complete temporary file** and compares it with the authenticated source digest **before committing** the final filename.
6. Record the verified final hash in the completion journal. Any response equivalent to `D` (“already complete”) must verify both the identity of the transfer and the integrity of the existing destination file.
7. Keep CRC32 only as an optional low-cost accidental-error diagnostic, not the security or final-file-integrity authority.

**Caution:** A SHA-256 value sent over the same unauthenticated, unencrypted connection is not enough to prevent a malicious man-in-the-middle from replacing both content and digest. Strong hashes and authenticated transport solve different problems and should be deployed together.

## 5. A second integrity bug: “already completed” is decided by metadata, not content

At `source/roshd_native.c:554–557`, `metaMatches()` compares stored metadata fields (sender name, device name, filename, file size, and timestamp). At `714–719`, matching completion metadata sets `completed=1`; at `733–734`, the receiver responds with the status byte `D`, potentially without re-hashing the destination file.

**Consequence:** A previously completed file that has subsequently changed can be reported as already delivered. This defect is separate from the resume-prefix CRC error. **Fix:** bind the completion record to an authenticated full-file hash and validate current destination content, with a documented policy for intentional changes to already-received files.

## 6. Networking and security findings

### Device discovery is unauthenticated

In `source/roshd_native.c:466–480` and `802–804`, the application accepts a UDP beacon when its fixed magic value and device-name checks pass, then records the name and source IP. There is no cryptographic proof that a message came from the previously known device. **Impact:** the peer list can display an impersonated device on an untrusted LAN. **Fix:** pair peers, assign stable cryptographic identities, authenticate discovery messages, and validate the peer identity again when the TCP session opens. Test only in an authorized, isolated lab network.

### Device names are not user authentication

The TCP sender transmits `localUser` and `localName` as self-reported strings (`583–585`). The receiver reads these fields (`703–712`) and displays them in its confirmation dialog (`725–727`). The local username is read from the Windows `USERNAME` environment variable (`1192–1195`), which is not a login protocol. **Impact:** the displayed name is not trustworthy proof of who is sending. **Fix:** authenticated enrollment and persistent device keys. A login/password feature is optional for the product, but robust device authentication is essential if trust is required.

### TCP payloads are not encrypted

The code sends file frames directly with `sendAll()` (`604–605`) and receives them with `recvAll()` (`744–751`). No TLS or authenticated encryption layer is present. **Impact:** confidentiality and in-transit authenticity are absent on untrusted networks. **Fix:** use a vetted, Windows-version-compatible TLS or authenticated-encryption implementation; confirm Windows 7 compatibility rather than assuming the latest OS APIs are available.

### Listener scope and input validation

The TCP listener binds to IPv4 address `0.0.0.0` on TCP 48762 (`783–788`). That can expose the listener on every eligible interface unless the OS firewall restricts it. Additional name/path validation issues appear around `511–517` and `674–683`. **Fix:** restrict firewall exposure to approved networks, validate reserved Windows filenames and normalized paths, and explicitly reject overlong paths instead of silently truncating them.

## 7. Reliability, concurrency, and shutdown findings

### A single connection can block all other incoming transfers

The TCP worker calls `receiveFile(client)` **inside the accept loop** (`789–790`). Therefore a large, slow, stalled, or user-prompt-blocked connection occupies the only receiving worker. **Fix:** separate accept from processing, dispatch accepted sockets to a **bounded worker pool**, give each session independent progress/cancellation state, and reject excess sessions gracefully. Bound both idle time and total handshake deadlines; the configured 180-second socket timeout (`403`) is not a whole-session deadline.

### Exit may wait indefinitely for workers

`waitCloseThread()` uses `WaitForSingleObject(thread, INFINITE)` (`774`), and the UI `WM_CLOSE` handler invokes `shutdownWorkers()` synchronously (`1179–1181`). Although sockets are shut down first (`775–781`), any worker that does not finish can stall the GUI's exit procedure. **Fix:** implement cooperative cancellation, cancel/unblock pending I/O, use a finite diagnostic join deadline and a worker-state report, and keep the UI responsive. Do not unconditionally terminate threads because that can leave files or locks inconsistent. The real Task Manager symptom must be reproduced on Windows before its precise cause is asserted.

### Retries reuse a possibly stale IP address

A queued job stores an IP (`375`), and reconnect attempts use `job->ip` (`579–582`). If DHCP changes the destination's address, the active job does not automatically resolve the new address by immutable device identity. **Fix:** re-resolve the authenticated peer on reconnect; refuse a new IP unless the expected device proves its identity.

### The send queue is not durable across restarts

The sender's queue is a memory array (`375–376`); the receiver stores partial data, but the sender does not persist queued jobs. On restart the user must add the source file again, as the README itself notes. **Fix:** use a crash-safe local transfer journal, reload pending transfers on startup, and re-check source file identity and permissions.

### Failed jobs are removed from the visible queue

`pruneFinishedQueue()` removes every entry whose state is `>=3` (`534–542`), while `sendWorker()` marks failures with state `4` (`636–643`). **Fix:** separate Completed, Failed, Cancelled, Active, and Waiting states; retain failed jobs with the error and a Retry action.

### Infinite retry is inappropriate for permanent failures

The sender loops until cancellation (`575–582`) with backoff (`616–621`). Error categories are not fully separated into transient and permanent. One sender-side size check also fails to enforce the receiver's 1 TiB header limit (`568–571` versus `709`), making oversize files liable to repeated rejection rather than an immediate useful error. **Fix:** classify failures, apply bounded or user-configurable retry policies, and validate limits before transmission.

### Disk operations can reduce throughput

The receiving loop calls `FlushFileBuffers()` after **every 1 MiB frame** (`744–751`). The receiver also re-reads the saved prefix for CRC reconstruction on every resume (`736–740`). Both add disk I/O. **Fix:** benchmark a crash-consistent checkpoint strategy using less frequent flushes and authenticated chunk hashes; prioritize correctness and crash recovery over raw throughput.

### More runtime concerns

The source also shows a single sender worker (`630–652`); send/receive progress sharing global counters (`364–365`, `392–395`); some use of `volatile` rather than comprehensive thread synchronization (`354–365`); UI-thread image decoding (`897–908`); listener startup failure paths with no automatic recovery (`783–788` and `794–801`); and incomplete verification of several `CreateThread` results (`834–838`). These are concrete architecture findings, but the performance and shutdown effects need Windows runtime testing.

## 8. Step-by-step debugging procedure

This is a **controlled, non-destructive test plan** for the developer or a friend who owns and can modify the project.

### Phase A — Establish a clean baseline

1. Unpack the **original ZIP** into a clean work directory. Record both SHA-256 hashes above. Do not alter the original evidence copy.
2. Inventory all source, compiled, and test files. Confirm that `roshd_native.c` is the native runtime and that Python is used for tests/build helpers only.
3. Run the bundled tests using the commands in Section 3. Log the exact commands, tool versions, stdout/stderr, and exit codes. Note that some tests verify strings in the source rather than executing the application.
4. Build a separate local **debug** variant with symbols (for example, `-g -O0` in an adapted build script); keep the release build untouched. Ensure the debugger can match symbols to that exact binary.

### Phase B — Reproduce the integrity defect

1. Run the safe Python CRC-state reproduction from Section 4 and retain the output.
2. In an isolated Windows LAN test, prepare one known test file and compute a source SHA-256 using `certutil -hashfile "C:\\test\\source.bin" SHA256`.
3. Start a transfer between two v0.8 machines; interrupt network access after several frames. Close the program cleanly and make a copy of the receiver's `.roshd.part` file for evidence.
4. With both applications stopped, alter **one byte in the lab copy** of the `.roshd.part` file, preserving its length, then place that altered file back at the expected resume path. Use only expendable test data.
5. Reopen both peers, re-add the identical source file, and resume. Compare the final receiver hash with the source hash using `certutil -hashfile "C:\\test\\received.bin" SHA256`.
6. Record whether the app reports success, whether the completed file actually matches, and the resume offset. A mismatch despite a successful status confirms the issue in the native executable. Do not generalize from the Python calculation alone.
7. Repeat the regression test with **the corrected implementation**; it must reject, roll back, or repair the corrupted prefix and ultimately produce a hash-identical file.

### Phase C — Debug the native call path

Set breakpoints or targeted tracepoints in `sendOne`, `receiveFile`, `crcPrefix`, `crcUpdate`, `sendAll`, `recvAll`, `tcpWorker`, `shutdownWorkers`, and `waitCloseThread`. Capture `transfer_id` (when introduced), socket handle, target IP, state transitions, resume offset, source-prefix digest, receiver-prefix digest, final digest, and `WSAGetLastError()`/`GetLastError()` at the point of failure. In the current code there is no structured transfer ID in the wire protocol; add one for the corrected version. Record numeric error codes with the Windows operation that produced them; one global `failureCode` field is not enough for forensic tracing.

### Phase D — Diagnose network and process behavior

With each peer and permission under your control:

```bat
ipconfig /all
netstat -ano | findstr ":48761"
netstat -ano | findstr ":48762"
tasklist /FI "IMAGENAME eq ROSHD-Transfer-x64.exe"
certutil -hashfile "C:\test\source.bin" SHA256
certutil -hashfile "C:\test\received.bin" SHA256
```

Review Windows Firewall rules for the private profile; verify direct client-to-client connectivity and whether the Wi-Fi access point enables client isolation. Capture traffic with an authorized packet analyzer if needed, but avoid capturing confidential real user files. Use Windows Event Viewer and a process/thread debugger or Process Explorer to identify threads blocking shutdown. Reproduce closure while (a) idle, (b) connecting, (c) awaiting receiver approval, (d) sending a large file, and (e) recovering after Wi-Fi loss. Record how long it takes for the process to disappear, but do not mistake the single-instance dialog for proof that the previous process has closed.

### Phase E — Stress and regression testing

- Repeat on Windows 7 x86/x64 and Windows 10 x64 using the supported v0.8 peer pairing.
- Test 0-byte, 1-byte, 1 MiB, 400 MiB, multi-GiB, and at-limit files; include unicode names, reserved names, long paths, low disk space, and read-only destinations.
- Interrupt power or network at checkpoints; test bad partial data, bad completion metadata, and a lost final ACK.
- Send from two machines to one receiver simultaneously; test slow or abandoned inbound connections to confirm the accept loop remains responsive.
- Switch DHCP addresses during a pending retry, with identity verification enabled.
- Measure throughput, CPU, private memory, disk I/O, socket count, open handles, number of workers, and actual end-to-end SHA-256 equality.
- Run restart tests: interrupted sender, interrupted receiver, crash/relaunch, and cancellation followed by retransmission.
- Ensure debugging tests generate persistent, privacy-conscious logs that identify a transfer without storing secret keys or file contents.

## 9. Recommended engineering fix order

**P0 — Integrity and safe file commit.** Fix the resume-prefix trust failure, implement sender-originated SHA-256 verification, validate `D` (“already complete”) against actual destination content, and make checkpoint/commit behavior crash-safe. Release only after a corrupted-partial-file regression test passes on the native executable.

**P1 — Security boundaries.** Authenticate peers with persistent keys; protect transfers with authenticated encryption; restrict firewall exposure and validate network/filename input. Avoid suggesting a decorative login screen as a substitute for peer authentication. Prioritize network isolation for any Windows 7 deployment.

**P1 — Reliable lifecycle and concurrency.** Replace serial `receiveFile()` handling with bounded receiving workers, independent cancellation, deadline-aware I/O, and non-blocking shutdown. Diagnose outstanding handles and deadlocks using actual Windows thread stacks.

**P2 — Durable queues and recovery.** Persist jobs and errors, resolve peers by verified identity rather than cached IP, classify temporary/permanent errors, allow explicit retry, and preserve errors long enough to inspect them.

**P2 — Performance and UX.** Benchmark checkpoint flush frequency, reduce unnecessary file re-reads, maintain per-transfer progress, move thumbnails away from the UI thread, and improve on-screen status.

**P2 — Toolchain and observability.** Restore defense-in-depth compiler protections where compatible, introduce traceable structured logs, create CI builds, and test the real Windows executables rather than treating source-string assertions or loopback references as equivalent.

## 10. Full source-evidence index (29 observations)

The following is a concise pointer index; it combines confirmed defects, design weaknesses, and test-dependent risks. A source reference is evidence of the implementation, **not** proof that every potential runtime outcome occurs on every machine.

| ID | Observation | Source file and lines | Status |
|---:|---|---|---|
| 01 | Resume can accept a corrupted saved prefix | `roshd_native.c:592–601, 738–740, 755–759` | Proven logic bug; native regression pending |
| 02 | “Already complete” trusts metadata rather than verified content | `roshd_native.c:554–557, 714–719, 733–734` | Proven logic weakness |
| 03 | UDP peer announcement has no authentication | `roshd_native.c:466–480, 802–804` | Confirmed security design gap |
| 04 | Sender identity relies on self-declared strings | `roshd_native.c:583–585, 703–712, 725–727` | Confirmed security design gap |
| 05 | TCP file payloads are unencrypted | `roshd_native.c:579–585, 604–605, 744–751` | Confirmed security design gap |
| 06 | Inbound TCP sessions are processed serially | `roshd_native.c:783–792` | Confirmed architectural limitation |
| 07 | Shutdown waits indefinitely for worker threads | `roshd_native.c:773–781, 1179–1181` | Runtime hang risk; Windows test required |
| 08 | Per-call receive timeout does not enforce session deadline | `roshd_native.c:403, 506–507, 703–710` | Resource-exhaustion risk |
| 09 | Reconnection uses a cached IP rather than stable device identity | `roshd_native.c:375, 579–582, 654–655` | Confirmed logic/design limitation |
| 10 | Sender queue is not restored after restart | `roshd_native.c:375–376, 630–634, 1209–1213` | Confirmed product limitation |
| 11 | Failed items are removed from the queue | `roshd_native.c:534–542, 636–643, 1157–1158` | Confirmed queue-state bug |
| 12 | Retry has no finite limit or full error classification | `roshd_native.c:575–582, 616–621` | Confirmed design limitation |
| 13 | Sender does not reject receiver-disallowed sizes up front | `roshd_native.c:568–571, 583–587, 703–710` | Source-inferred logic defect |
| 14 | `SO_RCVTIMEO`/`SO_SNDTIMEO` does not bound blocking `connect()` | `roshd_native.c:403, 577–582` | Connection-timeout risk |
| 15 | Every 1 MiB block forces a disk flush | `roshd_native.c:743–753` | Performance risk; benchmark needed |
| 16 | Resume rereads the entire stored prefix | `roshd_native.c:501–505, 736–740` | Confirmed repeated I/O |
| 17 | Global counters mix send and receive progress | `roshd_native.c:364–365, 392–395, 606–607` | Confirmed state-design limitation |
| 18 | Only one send worker is used | `roshd_native.c:630–652, 686–693` | Confirmed concurrency limit |
| 19 | Windows reserved filenames are not comprehensively rejected | `roshd_native.c:511–517` | Input-validation gap |
| 20 | Some path-copy operations silently truncate names | `roshd_native.c:385–387, 674–683, 1173–1175` | Path-correctness risk |
| 21 | Listener startup failures lack an automatic recovery supervisor | `roshd_native.c:783–788, 794–801, 834–838` | Confirmed operational gap |
| 22 | Some worker creation results are not fully checked | `roshd_native.c:834–838` | Error-handling gap |
| 23 | Build disables stack protector | `build_native.sh:172–179` | Confirmed defense-in-depth gap |
| 24 | `volatile` is used where full concurrency synchronization is needed | `roshd_native.c:354–365, 630–634, 1149–1154` | Concurrency risk; test required |
| 25 | `USERNAME` is mistaken for an identity label | `roshd_native.c:1192–1195, 583–585` | Confirmed identity-model gap |
| 26 | Image decode can run in UI render paths | `roshd_native.c:657–663, 878–908` | UI responsiveness risk |
| 27 | Peer/history metadata lacks application-layer encryption | `roshd_native.c:406–413, 444–455` | Privacy consideration (OS ACLs still apply) |
| 28 | No durable, structured transfer event log | `roshd_native.c:565–570, 1161–1168` | Confirmed observability gap |
| 29 | Single-instance mutex is scoped to a Windows session | `roshd_native.c:1188–1192` | Intent-dependent limit, not necessarily a bug |

## 11. Acceptance criteria for a fixed release

A corrected release should not be labeled “stable” solely because a 400 MiB reference simulation passes. The minimum credible acceptance evidence is:

1. **Integrity:** Every successful transfer has the same source/destination SHA-256, including after the saved prefix is modified, corrupt metadata is introduced, or the final acknowledgment is lost.
2. **Resumption:** The exact verified offset is resumed; unverified saved bytes are rejected or retransmitted. The transfer survives temporary network loss and application restart under a documented recovery policy.
3. **Security:** The receiver authenticates the sending device, and packet payloads are encrypted and integrity-protected when used beyond a fully trusted LAN.
4. **Concurrency:** An idle, slow, or blocked inbound session does not indefinitely prevent a second authorized peer from being served.
5. **Clean shutdown:** The process exits without leftover worker tasks or dangling network handles across the tested operating systems and failure conditions.
6. **Traceability:** Every retry, failure, restart, commit, and shutdown can be correlated to a transfer ID in safe diagnostic logs.
7. **Compatibility:** The exact built x86 and x64 binaries are tested on the target Windows versions, and compatibility limitations are documented.

## 12. Conclusion

ROSHD TRANSFER v0.8 has a reasonable small-LAN product concept and a working-looking file-frame/partial-file architecture, but its present success criteria are weaker than reliable file integrity requires. Its **critical defect** is the resumed CRC32 trust path: the sender accepts the receiver's checksum state for bytes it has not independently validated, allowing a corrupted partial prefix to become a falsely successful transfer. The “already complete” metadata path compounds that risk. Separately, unauthenticated peer discovery, plaintext TCP, serial receiving, indefinite worker joins, ephemeral queues, and limited diagnostics make the application unsuitable for high-assurance or untrusted-network use without remediation.

The practical next step is not to add Python, SSH, or another backend by default. It is to **fix the native C/Winsock protocol, define authenticated transfer identity, strengthen final-file verification, and test the actual executables under realistic Windows and Wi-Fi faults**. Python may remain useful for deterministic regression tests and build automation, but it does not replace native runtime testing.

---

**Publication note:** This is an authorized, source-based engineering assessment. It describes observed implementation behavior and risk, not a claim that a live system has been compromised. Code snippets marked as reformatted are explanatory excerpts; authoritative line-exact code remains in the original source archive and the associated source-evidence package.
