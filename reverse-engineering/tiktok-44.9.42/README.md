# TikTok 44.9.42 — RE artifacts

Reverse-engineering working directory for **com.zhiliaoapp.musically
v44.9.42 (versionCode 2024409420)**, the build installed on the
session-15 device.

## APK reference

The APK itself is published as a GitHub Release on this repository,
not committed to the tree (380 MB):

* Release URL: https://github.com/unreadrr/privacy-mode-pub/releases/download/tiktok/tiktok-44-9-42.apk
* SHA-256: `3f2d6fda7b9d9287c5b812d68ba302e2a5ad0448b4767ffbe08e3dab25dcedba`
* Pulled into local working dir at `tiktok-44.9.42.apk` (gitignored).

## Native lib survey (session 15)

`native-exports.txt` is the partial defined-symbol survey of the
arm64-v8a libs we care about for L1-L6:

| Lib | Role | What we look for |
|---|---|---|
| `libttboringssl.so` | TT-bundled BoringSSL fork — most likely L6 plaintext path for bytedance traffic | `SSL_write` @ `0x000338f8`, `SSL_read` @ `0x00033648` |
| `libsscronet.so` | TT's wrapper around Cronet / chromium net stack | `SSL_*` symbols if present, plus URL / Request entry points |
| `libttcrypto.so` | TT crypto helpers (sign / TEA / AES around the L6 payload) | TEA-like encryption primitives, `dispatch`-named entry points |
| `libnpth.so` + `libnpth_unw.so` | NPTH = BD's anti-Frida agent + native-stack-unwinder | `npth_dlsym_symtab`, `walk_runtime_threads`, integrity-check entry points |
| `libmetasec_ov.so` | MetaSec OV (env-probe for fingerprint collection) | top-level `j*` dispatch into device probes |
| `libCepEngine.so` + `libCepAuth.so` | CepEngine signs the upload payload | sig keys, AES variants, sign-tag entry points |
| `libcms_ov.so` | CMS env-probe | likely overlap with metasec_ov |

## Findings carried forward to private repo

* Session 15 / `findings-log.md §17` documented in detail. In short:
  hooks installed via Frida `Interceptor.attach` on libc / libart die
  in 7-30 s under NPTH text-section integrity scan; hooks on system
  `libssl.so` and the vendor `stable_cronet_libssl.so` survive.
  This RE working directory is where we'll figure out (a) the
  NPTH integrity-check function we need to neutralise for v0.1.8.1,
  and (b) why `findExportByName('SSL_write')` returned null on
  `libttboringssl.so` despite the symbol being in `.dynsym`.

## How to update

When pulling in JADX decompilation, IDA `.i64` databases, function
annotations, etc., commit them under this directory. **Do not**
commit the .apk itself — keep it in the GitHub Release.
