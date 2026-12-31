# Toy Story 3 Complete Edition Launcher (Lite Edition) — Kerangka Proyek

Target perangkat: 4 GB RAM, **Qualcomm Snapdragon 662 (Adreno 610)** dan
**MediaTek Helio G80 (Mali-G52)**. Satu ABI: `arm64-v8a`.
Bahasa: Kotlin (UI) + C++17 (JNI/NDK). Tanpa Jetpack Compose, tanpa AndroidX.

---

## 1. Pohon berkas

```
.
├── settings.gradle.kts               # pluginManagement + dependencyResolutionManagement
├── build.gradle.kts                  # pin AGP 8.5.2 & Kotlin 1.9.24 (apply false)
├── gradle.properties                 # jvmargs 2 GB, parallel, caching, buildConfig/aidl off
├── gradle/wrapper/gradle-wrapper.properties   # Gradle 8.7
├── .gitignore                        # abaikan build/, .cxx/, assets/runtime/*, third_party/
└── app/
    ├── build.gradle.kts              # abiFilters arm64-v8a, ViewBinding, minify+shrinkResources
    ├── proguard-rules.pro            # -keep NativeBridge, ProgressCallback, custom view, Activity
    └── src/main/
        ├── AndroidManifest.xml
        ├── assets/
        │   ├── runtime/.gitkeep      # <- box64_wine_lite.tar.xz diletakkan di sini
        │   └── drivers/.gitkeep      # <- turnip_icd.so (opsional)
        ├── cpp/
        │   ├── CMakeLists.txt
        │   ├── native-lib.cpp
        │   └── core/
        │       ├── safe_paths.{h,cpp}
        │       ├── stream_archive.{h,cpp}
        │       ├── launch_config.{h,cpp}
        │       ├── memory_tuner.{h,cpp}
        │       └── process_launcher.{h,cpp}
        ├── java/com/nvtoybox/ts3lite/
        │   ├── MainActivity.kt
        │   ├── GameActivity.kt
        │   ├── VirtualControllerView.kt
        │   ├── NativeBridge.kt
        │   ├── GpuProfile.kt
        │   ├── GameResolution.kt
        │   ├── MemoryMonitor.kt
        │   ├── StorageAccess.kt
        │   ├── ElfInspector.kt
        │   ├── GamepadState.kt
        │   ├── ProgressCallback.kt
        │   └── Immersive.kt
        └── res/
            ├── drawable-nodpi/logo_1x1.jpg        # 512x512  (1:1)  -> ikon aplikasi
            ├── drawable-nodpi/bg_menu_16x9.jpg    # 1280x720 (16:9) -> latar menu awal
            ├── drawable/ic_launcher_background.xml, ic_launcher_foreground.xml
            ├── drawable/panel_bg.xml, panel_warning.xml
            ├── mipmap-anydpi-v26/ic_launcher.xml, ic_launcher_round.xml
            ├── layout/activity_main.xml, activity_game.xml
            └── values/strings.xml, colors.xml, themes.xml
└── tools/host-tests/
    ├── run_host_tests.sh
    └── test_core.cpp
```

### Peran tiap berkas kunci

| Berkas | Tanggung jawab |
|---|---|
| `app/build.gradle.kts` | `ndk { abiFilters += "arm64-v8a" }`, `viewBinding = true`, release `isMinifyEnabled`/`isShrinkResources` true, `useLegacyPackaging = true`, `noCompress += ("xz","so")`, `-DANDROID_STL=c++_static`, `-DTS3LITE_FETCH_XZ=$fetchXz` |
| `AndroidManifest.xml` | `MANAGE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE` (maxSdk 32), `WRITE_` (maxSdk 28), `largeHeap`, `extractNativeLibs`, `hardwareAccelerated`, `landscape` untuk kedua Activity, `GameActivity` tidak diekspor, **tanpa** izin INTERNET |
| `core/safe_paths.*` | sanitasi nama entri arsip: tolak absolut, `..`, `\`, NUL/kontrol, setuid, perangkat khusus |
| `core/stream_archive.*` | ekstraktor tar & tar.xz **streaming** (buffer tetap ±128 KiB), `O_NOFOLLOW|O_EXCL`, mode 0600/0700, symlink hanya di dalam root |
| `core/launch_config.*` | tabel env Box64/Wine/DXVK, `dxvk.conf`, argv `box64 wine explorer /desktop=TS3Lite,<W>x<H> <exe>`, whitelist resolusi |
| `core/memory_tuner.*` | baca `/proc/meminfo`, `malloc_trim`, `posix_fadvise(POSIX_FADV_DONTNEED)` |
| `core/process_launcher.*` | `fork`/`execve` **tanpa shell** (anti command injection CWE-78), `setsid`, log ke berkas, error pipe |
| `native-lib.cpp` | JNI: `extractArchive`, `writeDxvkConf`, `launchGame`, `stopGame`, `availableMemoryKb`, `updateGamepad`, `attachSurface` |
| `MainActivity.kt` | indikator RAM + peringatan < 1,5 GB, RadioGroup profil & resolusi, tombol folder/Turnip/MAIN SEKARANG |
| `GameActivity.kt` | overlay `SurfaceView` + gamepad, tombol keluar |
| `VirtualControllerView.kt` | gamepad XInput berbasis `Canvas`, tanpa PNG, tanpa alokasi di `onDraw` |
| `ElfInspector.kt` | validasi ELF64 AArch64 sebelum `.so` Turnip dianggap sah |

---

## 2. Penempatan runtime di `assets/`

```
app/src/main/assets/
├── runtime/
│   └── box64_wine_lite.tar.xz     # WAJIB — arsip runtime
└── drivers/
    └── turnip_icd.so              # opsional — hanya profil Snapdragon
```

### Kontrak isi arsip

Arsip diekstrak ke `<filesDir>/usr`, lalu native menjalankan:

```
<filesDir>/usr/bin/box64
<filesDir>/usr/bin/wine
  explorer /desktop=TS3Lite,<W>x<H>
  <folder game>/Toy Story 3 Complete Edition.exe
```

Struktur internal yang diharapkan (relatif terhadap root arsip):

```
bin/box64          bin/wine          bin/wineserver
lib/               lib/wine/x86_64-unix/   lib/wine/i386-unix/
usr/lib/           (mesa / turnip / libGL bila perlu)
```

### Aturan yang ditegakkan ekstraktor

- Entri absolut (`/...`), mengandung `..` atau `\`, **hardlink**, symlink keluar root,
  setuid/setgid, dan device node ditolak lalu dihitung sebagai `skipped`.
- Berkas ditulis dengan `O_NOFOLLOW | O_EXCL`; mode akhir `0600`, atau `0700` bila
  entri aslinya executable (sehingga `bin/box64` dan `bin/wine` langsung dapat
  dieksekusi) — grup/other tidak pernah mendapat bit akses (CWE-732).
- Menulis melalui direktori yang ternyata symlink ditolak (CWE-59).
- RAM tidak naik saat ekstraksi karena buffer streaming tetap.

### Dukungan `.xz`

`liblzma` disediakan lewat salah satu dari:

1. **Prebuilt** — `app/src/main/cpp/third_party/lzma/include/lzma.h` dan
   `.../lib/arm64-v8a/liblzma.a`;
2. **Unduh saat build (default)** — `-DTS3LITE_FETCH_XZ=ON`, xz 5.4.6 dengan
   SHA256 `aeba3e03bf8140ddedf62a0a367158340520f6b384f75ca6045ccc6c0d43fd5c`.
   Matikan dengan `-PTS3LITE_FETCH_XZ=OFF` bila mesin offline.

Prebuilt selalu menang atas unduhan. Tanpa keduanya library tetap terkompilasi,
namun hanya `.tar` yang dapat diekstrak dan JNI mengembalikan
`CODE_DECODER_UNAVAILABLE`.

`assets/drivers/turnip_icd.so` disalin ke `<filesDir>/drivers/turnip_icd.so` pada
peluncuran pertama profil Snapdragon. Driver yang dipilih manual lewat tombol
**Pasang Turnip Driver (.so)** diperiksa dulu (ELF64, little-endian, `ET_DYN`,
`e_machine = 183 / AArch64`) sebelum menempati nama berkas final.

---

## 3. Environment peluncuran

Box64 / dynarec:

```
BOX64_NOBANNER=1        BOX64_DYNAREC=1
BOX64_DYNAREC_BIGBLOCK=2    BOX64_DYNAREC_STRONGMEM=0
BOX64_DYNAREC_SAFEFLAGS=0   BOX64_DYNAREC_FASTNAN=1
BOX64_DYNAREC_FASTROUND=1   BOX64_DYNAREC_CALLRET=1
BOX64_DYNAREC_WAIT=0
```

Wine / DXVK:

```
WINEESYNC=1                 DXVK_STATE_CACHE=1
DXVK_STATE_CACHE_PATH=<prefix>/dxvk_cache
DXVK_CONFIG_FILE=<filesDir>/dxvk.conf
DXVK_LOG_LEVEL=none         MESA_SHADER_CACHE_MAX_SIZE=64M
```

`dxvk.conf` (inti):

```
d3d9.maxFrameLatency = 1
dxvk.numCompilerThreads = 2
d3d9.maxAvailableMemory = 384
dxgi.maxDeviceMemory = 512
d3d9.textureMemory = 256
```

| Profil | Backend | Env khusus |
|---|---|---|
| Snapdragon 662 (Adreno 610) | Turnip Vulkan + DXVK (`WINEDLLOVERRIDES ...=n`) | `MESA_VK_WSI_PRESENT_MODE=immediate`, `TU_DEBUG=noconform`, `GALLIUM_DRIVER=freedreno`, `VK_ICD_FILENAMES=<turnip>`, `DXVK_HUD=fps` |
| Helio G80 (Mali-G52) | WineD3D OpenGL + VirGL/Vortek (`...=b`) | `MESA_GL_VERSION_OVERRIDE=4.5`, `MESA_GLSL_VERSION_OVERRIDE=450`, `GALLIUM_HUD=fps`, `GALLIUM_DRIVER=virpipe` |

Profil Mali sengaja **tidak** memaksa `zink`, karena itu akan mengembalikan jalur
GL ke Vulkan yang justru dihindari di Mali-G52.

Resolusi virtual desktop dibatasi whitelist: **854x480**, **960x540**, **1280x720**
(`ts3::is_supported_resolution`), sehingga Intent yang dimodifikasi tidak dapat
meminta framebuffer besar.

---

## 4. Verifikasi yang sudah dijalankan

| Pemeriksaan | Hasil |
|---|---|
| Uji native core di host **dengan liblzma** | 93 pemeriksaan, **0 gagal** (termasuk ekstraksi `tar.xz` streaming) |
| Uji native core tanpa liblzma | 83 pemeriksaan, 0 gagal (kasus `.xz` di-skip) |
| Parsing XML resource | 12 berkas valid |
| Resolusi referensi `@string/@color/@drawable/@id/@style/@mipmap/@layout` | 0 hilang |
| Keseimbangan kurung 12 berkas Kotlin | semua seimbang, 0 TODO/placeholder |
| Rasio aset gambar | logo 512x512 (1.000), latar 1280x720 (1.778) |

Belum dapat diuji di sandbox ini: kompilasi Kotlin/Gradle dan perakitan APK penuh
(tidak tersedia JDK, Android SDK, maupun NDK). `gradle-wrapper.jar` juga belum
disertakan; dibuat oleh Android Studio atau `gradle wrapper`.
