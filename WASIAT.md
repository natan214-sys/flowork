# WASIAT UNTUK AGENT PENERUS — ROADMAP LENGKAP, KERJA DALAM BATCH

Tanggal: 26 Desember 2026, 09:22 +07:00

## PERINGATAN KERAS: JANGAN BUILD SETELAH SATU FITUR

Jangan menghabiskan waktu dengan full build/fixed-point setiap menyelesaikan
satu item kecil. Pilih beberapa pekerjaan yang saling bergantung atau satu
acceptance gate yang utuh, kerjakan sebagai satu batch, lalu jalankan satu
rangkaian build dan verifikasi penuh pada akhir batch. Selama batch, jalankan
check/test terarah sesudah perubahan terkait agar regresi cepat diketahui.
Jangan menurunkan type-safety, menutup roadmap, atau menyebut fitur selesai
sebelum contoh, tes positif/negatif/integrasi, dan acceptance gate yang relevan
benar-benar lulus.

Setelah satu batch lolos semua gate, dokumentasikan perubahan dan publikasikan
melalui updater yang benar. Jika perubahan hanya pada workspace/root FloworkOS,
gunakan `python3 /home/mrflow/Projects/update.py`. Jika perubahan ada di
FlowCode, gunakan `python3 /home/mrflow/Projects/FlowCode/update.py`. Dilarang
push manual atau memakai GitHub tool sebagai jalur push. Sesudah upload,
jalankan updater dengan `--dry-run` sampai `changed: 0`. Jangan mencantumkan
Copilot sebagai author/contributor.

## BATAS FloworkOS — TIDAK BOLEH DILANGGAR

- FlowCode adalah bahasa dan proyek utama. Jika OS membutuhkan fitur yang
  belum tersedia, lengkapi compiler/runtime/stdlib FlowCode; jangan pindahkan
  logika OS ke bahasa lain.
- Di luar kode FlowCode, hanya kernel Linux dan Slint yang diizinkan.
- Semua userland, layanan, utilitas, device integration, display/window system,
  compositor, dan logika FloworkOS harus FlowCode.
- Dilarang menggunakan atau mengimplementasikan X11/X.Org, Wayland server, atau
  display server/compositor eksternal.
- Slint adalah pengecualian GUI; integrasi FloworkOS dengannya harus
  dikendalikan FlowCode. Jangan membuat host/adapter FloworkOS buatan sendiri
  dalam C++, Rust, atau bahasa lain.
- Jangan mulai implementasi display/userland FloworkOS sebelum closure `#025`
  dan feasibility Slint yang patuh batas FlowCode dibuktikan. Roadmap yang tidak
  menjadi prasyarat tetap dicatat di bawah; jangan mengerjakan fitur spekulatif
  hanya demi mengurangi jumlah backlog.

## STATUS TERAKHIR YANG SUDAH DIVERIFIKASI

1. **Wave 80**: float capture dan direct float-return closure WASM selesai dan
   sudah dipublikasikan.
2. **Wave 81**: metadata closure kini mengikuti alias lokal `wasm_map` dan
   `wasm_list`; mismatch closure/non-closure melalui alias ditolak. Lifecycle
   native/VM/Node WASM menghasilkan `12, 15, 12, 15, 15, 15` dan meliputi
   maker/capture, return, callback passing, map/list alias storage/retrieval,
   repeated calls, growth, churn, dan pemanggilan setelah churn.
3. Gate Wave 81 lulus: fixed-point `flowc` identik, `verify.sh` 12/12
   (Phase 1 11/11, Phase 2 101/101), conformance 113/113 contoh dan 193/193
   supported probes, 26 negatif WASM closure, fuzz 220/220 tanpa crash,
   checksum 9/9, serta W^X/static ELF 9/9. `bin/flow_wasm` 123,469 B,
   SHA-256 `236363dcd926d03b4e5ed96de6c32ac45ccdc9be577f4481f32ae738d585b85e`.
4. Wave 81 sudah dipublikasikan melalui `FlowCode/update.py`; dry-run setelah
   upload menunjukkan `changed: 0`. `#025` tetap **PARTIAL**. Jangan mengulang
   build Wave 81 atau mengeklaim item `#025` selesai.
5. Catatan otoritatif: source dan tes aktif, `FlowCode/doc/ROADMAP.md`,
   `FlowCode/doc/DONE.md`, `FlowCode/doc/TEST_RESULTS.md`, dan
   `/home/mrflow/Projects/roadmap.md`. Wasiat ini hanya indeks kerja, bukan
   pengganti status di roadmap.

## SEMUA PEKERJAAN ROADMAP YANG MASIH TERBUKA

Daftar berikut merangkum checkbox terbuka pada kedua roadmap per tanggal di
atas. Verifikasi lagi sebelum mulai; jangan menyalin status lama secara buta.

### A. FlowCode — wajib lebih dulu untuk OS

#### `#025` — closures masih PARTIAL

- **025.9 — WASM parity:** tambahkan typing collection parameter; lanjutkan
  coverage capture/return berdasarkan contoh konkret; verifikasi storage,
  escape, mismatch, lifetime, container/GC, dan parity native/VM/WASM untuk
  bentuk yang didukung; pertahankan kompatibilitas FLWC v1/v2. Float-returning
  closures masih dilarang sebagai `fn(int) -> int` callback dan dalam
  collection.
- **025.10 — end-to-end lifecycle:** perluas coverage error-path dan integrasi
  ke setiap bentuk closure/capture/return yang memang didukung; uji create,
  capture transfer, return, callback/parameter passing, storage/retrieval,
  repeated invocation, churn/GC, serta pemulihan/kegagalan. Jalankan double
  fixed-point, verify, conformance, dan fuzz pada akhir batch.
- Tutup parent `#025` hanya setelah seluruh sub-gate lulus. Belum ada
  unique-owner atau automatic `Drop` untuk file handle; handle native tetap
  copyable generation-checked alias dengan close eksplisit.

#### Inventory bahasa yang DEFERRED di roadmap FlowCode

Catat sebagai backlog terbuka, bukan prasyarat otomatis untuk OS. Implementasi
hanya sesuai urutan batch dan kontrak dependensi:

- **026** reference di pattern matching; **027** low-level unchecked memory;
  **028** async/await; **029** reverse FFI dari FlowCode; **030** dynamic
  dispatch/trait objects.
- **091** reference/borrow; **101** borrow/move elemen collection; **131**
  borrow payload Option/Result; **152** explicit drop; **159** atomic `Arc`.
- **162–163** thread spawn/join; **166–168** Mutex, RwLock, inter-thread
  channel; **170–173** thread-safe once/lazy global, barrier, condition
  variable.
- **191–195** `Drop`, dereference overload, `Send`/shared-reference markers,
  operator overload.
- **217–219** `transmute`, pinning, `catch_fatal`.
- Jangan melompati prasyarat: ownership/borrowing mendahului `Drop`/`Arc`;
  thread-safe GC, cancellation, ownership, dan shutdown mendahului concurrency;
  async mendahului pinning; FFI/raw memory tetap dibatasi capability dan Safe
  Core.

#### Phase 5 — security, hardening, distribution

- **5.3 hosted AFL++ fuzzing:** publikasikan fix `core_pattern` berbasis pipe,
  verifikasi workflow hosted `.github/workflows/fuzz.yml`, dan investigasi
  crash/hang yang tersimpan. Local AFL++ QEMU-mode smoke sudah tercatat.
- **5.2 aggregate memory budget:** implementasikan setelah concurrency
  multi-task (B7) ada; pertahankan per-task quota opt-in sampai pengukuran
  self-hosting memadai.

#### Phase 8 — native backend optimization

- **8.3** loop-invariant code motion dan full SSA IR.
- **8.4** general linear-scan register allocator untuk locals, loops, dan
  cross-call dengan GC root invariants tetap terjaga.
- **8.6** SoA otomatis dan flat/unboxed collections berdasarkan tipe dan escape.
- **8.8** auto-vectorization untuk loop numeric contiguous dan evaluasi
  AVX2/runtime dispatch.
- Jangan melakukan optimisasi tanpa workload ekuivalen, output benar, dan
  benchmark reproducible.

#### Phase 11 — ekosistem interop eksternal (bukan komponen FloworkOS)

- **PI-3:** thin packages `flowcode-rs`, `flowcode-py`, `flowcode_dart`, dan
  `flowcode-go`, seluruhnya di luar core `bin/`.
- **PI-4 / #029:** reverse FFI, tunggu B8 dan native/CI rebuild.
- **FT-F1/F2:** Flutter Linux NDJSON sidecar lalu `dart:ffi` in-process,
  termasuk timeout/crash/shutdown serta latency/RSS benchmark.
- **FT-F3/F4:** Flutter multi-OS dan Web melalui WASM; tunggu portability ports.
- **FT-T1/T2:** Tauri v2 Linux sidecar lalu in-process plugin eksternal yang
  memakai `libflowcode_ffi.so`.
- **FT-T3.2/FT-T4:** demo Tauri hybrid WASM/sidecar dan signed multi-OS bundles
  setelah portability ports.
- Polyglot ini hanya untuk FlowCode ecosystem eksternal; tidak mengendurkan
  batas bahasa FloworkOS.

### B. FloworkOS — setelah `#025` dan feasibility Slint

#### Tahap 3 — ganti BusyBox secara bertahap

- Ganti BusyBox shell di `/init`, `init-rootfs`, `init-slint` dengan entrypoint
  FlowCode; pertahankan error reporting dan console.
- Ganti mount `proc`, `sysfs`, tmpfs melalui API FlowCode dengan capability,
  validasi argumen, status error, dan tes efek mount.
- Ganti dua pemanggilan `sync` dengan mekanisme FlowCode dan tes kegagalan /
  persistensi.
- Tentukan kebutuhan symlink `uname`, `ls`, `cat`, `poweroff`, `reboot`;
  implementasikan pengganti FlowCode atau hapus symlink/referensi yang tak
  perlu.
- Setelah tiap migrasi, tes image dan boot QEMU serta jalur error. Image final
  tidak boleh memuat BusyBox/applet symlink.

#### Tahap 4 — runtime display yang masih terbuka

- Verifikasi runtime display-mode change. Slint LinuxKMS 1.19.1 hanya memilih
  mode saat startup; butuh jalur FloworkOS yang dapat mengendalikan modeset.

#### FO-0 dan FO-5 — kontrak dan integrasi FlowCode-controlled Slint

- **FO-0:** bekukan Linux x86_64/DRM/KMS/evdev/Slint/FlowCode sebagai stack;
  nyatakan X11 dan host/adapter OS non-FlowCode terlarang; definisikan status
  `ERR_UNSUPPORTED_CAP`, `ERR_DENIED`, `ERR_TIMEOUT`, dan resource exhaustion.
- **FO-5:** lakukan feasibility spike Slint tanpa host/adapter FloworkOS
  buatan sendiri; buktikan UI creation, surface attachment, property update,
  event/callback, worker lifecycle, removal, dan clean shutdown. Logika UI/OS
  harus tetap FlowCode. Hapus host C++ dari jalur final hanya sesudah alternatif
  FlowCode end-to-end lulus. Jika boundary tidak bisa dipenuhi, dokumentasikan
  blocker dan berhenti—jangan membuat adapter terlarang.

#### FO-1 — callback OS

- Tuntaskan `#025`; buat contoh event dispatch, UI callbacks, socket readiness,
  removal; tambah positive/negative/end-to-end tests dan fixed-point gates.
- Acceptance: service dapat register, retain, invoke, remove callbacks tanpa
  leak/duplikasi ownership.

#### FO-2/FO-3/FO-4 — APIs yang dibuktikan prototype

- **FO-2:** tetapkan ownership descriptor dan cleanup; tambah Unix stream /
  datagram, nonblocking accept/read/write, partial I/O, poll/epoll, `EINTR`,
  readiness snapshots, mandatory timeout, serta FlowCode socket demo.
- **FO-3:** uji embedded NUL, non-UTF-8, partial frames, panjang payload;
  tambahkan byte cursors/slices, bounded reads, endian conversion hanya jika
  contoh membuktikan gap. Cegah overflow/underflow dan gunakan structured
  errors.
- **FO-4:** capability-gated open/enumeration perangkat `/dev/dri/*` dan
  `/dev/input/event*`; typed minimal DRM/KMS/evdev operations; bounded buffer
  handles/dimensi/format; tidak membuka unrestricted ioctl/raw pointer; tes
  allowed/denied/device-absent.

#### FO-6 dan Tahap 5 — display/window system FloworkOS

- **5.1:** bekukan kontrak surface/window identity, ukuran, pixel format,
  stride, ownership/lifetime buffer, present/damage/batas alokasi; input seat,
  focus, z-order, resize, lifecycle; overflow, limits, error/status, timeout,
  backpressure, client mati/hang; contoh protokol valid/invalid.
- **5.2:** FO-5 Slint feasibility harus terbukti tanpa host/adapter terlarang.
- **5.3:** tambah hanya API DRM/KMS, evdev, buffer, event, synchronization yang
  diperlukan kontrak; capability checks, bounded handles, error test, QEMU.
- **5.4:** FlowCode single-client server/compositor stabil; create surface,
  validate buffer, present frame, clean close.
- **5.5:** redraw/damage, presentation/backpressure, input routing/focus,
  resize/modeset runtime, client crash/timeout.
- **5.6:** integrasikan satu app Slint sebagai client; real input mengubah
  FlowCode state, redraw, resize, shutdown.
- **5.7:** baru setelah satu client stabil, minimal dua client/window dengan
  limits, routing/focus, z-order, isolation, redraw, backpressure, independent
  close.
- **5.8:** hapus C++/NDJSON prototype host dari final image/path hanya setelah
  FlowCode-controlled Slint end-to-end lulus.
- **5.9:** acceptance valid/malformed protocol, bad buffer/dimensions, missing
  DRM/input, crash/hang, timeout/backpressure, misrouted input, resize, shutdown;
  pastikan tidak ada X11/X.Org/Wayland/external display server.

#### FO-7/FO-8 dan Tahap 6 — isolation dan release

- **FO-7:** capability profiles per service; FlowCode-controlled namespace,
  cgroup and/or seccomp setup; pisahkan privileged device setup dari untrusted
  app; tes allow/deny/crash/timeout/leaked fd. Isolation dan privileged
  separation mendahului multi-client/untrusted workloads.
- **FO-8:** reproducible QEMU boot; jalankan FlowCode init/service + controlled
  Slint; buktikan input redraw/present, runtime resize/display update,
  guest-initiated clean shutdown; failure tests missing DRM/input, corrupt
  frames, denied device; log versi dan hashes.
- **Tahap 6:** pilih perangkat fisik dan kernel drivers; bandingkan mainline
  dengan kernel LTS yang masih didukung sebelum mengunci basis jangka panjang;
  tentukan privilege/update/configuration/recovery; setelah QEMU/userland stabil,
  buat bootloader dan installer; regressi tiap image rilis serta catat batas
  hardware.

## ATURAN BATCH DAN ACCEPTANCE

1. Kerjakan urutan dependensi, bukan semua backlog sekaligus:
   **Batch A:** tutup sisa `#025.9` dan `#025.10` dengan beberapa subfitur
   closure yang saling terkait, tes terarah, lalu satu fixed-point/full gate.
   **Batch B:** bounded Slint feasibility + FO-0/5.1 kontrak (berhenti jika
   FlowCode-only boundary gagal). **Batch C:** FloworkOS FlowCode APIs hanya
   untuk gap yang dibuktikan; batchkan beberapa operation/error paths sebelum
   image/QEMU full gate. **Batch D+:** single-client display, isolation,
   multi-client, lalu release. Deferred language/Phase 5/8/11 tetap roadmap
   dengan urutan dependensi sendiri.
2. Untuk setiap batch, tetapkan scope/acceptance terlebih dahulu; jalankan
   targeted check/test sesudah item terkait, tetapi tunda expensive full build
   sampai semua planned subitems di batch itu selesai.
3. Sebelum menandai closure/compiler batch selesai: jalankan
   `scripts/rebuild_flowc.sh`, `env -i PATH=/usr/bin:/bin sh scripts/verify.sh`,
   `python3 scripts/conformance.py`, `python3 scripts/fuzz_smoke.py`, checksum
   dan W^X. Tambahkan contoh dan tes positif, negatif, integrasi; ukur parity
   output, jangan menebak.
4. Untuk FloworkOS batch, jalankan workflow image/QEMU setelah beberapa
   perubahan terkait selesai; simpan exact command, tool/kernel config, logs,
   status error, dan checksums. QEMU host shutdown bukan bukti guest shutdown.
5. Roadmap hanya memuat pekerjaan terbuka. Setelah acceptance lulus, hapus
   tugas/checklist selesai dari roadmap dan pindahkan ringkasan serta bukti ke
   `DONE.md`; jangan menyimpan checkbox selesai. Perbarui `ARCHITECT.md` dan
   README relevan; setiap perubahan README FlowCode harus disertai update
   `GITHUB_COMMIT_MESSAGE` di `FlowCode/update.env`.
6. Selesai satu batch: dry-run updater, cek daftar file, publish lewat updater
   proyek yang tepat, lalu dry-run hingga `changed: 0`. Jangan memasukkan
   token, `.env`, atau data rahasia.

## PERINTAH REPO

```sh
python3 /home/mrflow/Projects/up.py
python3 /home/mrflow/Projects/update.py
python3 /home/mrflow/Projects/FlowCode/update.py
```

Updater yang dipakai untuk publikasi harus sesuai scope perubahan; jangan
menjalankan ketiganya secara membabi buta.
