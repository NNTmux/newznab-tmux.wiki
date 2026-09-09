# RapidYenc native yEnc decoding

NNTmux supports optional native yEnc decoding through [RapidYenc](https://github.com/animetosho/rapidyenc), a C-compatible library with SIMD acceleration. PHP loads the shared library through FFI. The built-in PHP decoder remains available when native decoding is not installed or cannot be used.

This integration accelerates article payload decoding. NNTmux still handles yEnc framing, metadata and strict size/checksum validation in PHP. NNTP downloads retain tolerant decoding: choosing RapidYenc does not enable checksum rejection or change alternate-provider policy. Payloads with an unmatched terminal escape use PHP recovery even when the selected backend is RapidYenc.

## Requirements

Use a current NNTmux checkout containing `scripts/build-rapidyenc.sh` and `config/yenc.php`.

Native decoding requires:

- Linux CLI PHP, including Linux under WSL, using a non-threaded (NTS) PHP build.
- The PHP FFI extension loaded and permitted in the CLI configuration.
- CMake, a C++ compiler, a build tool such as Make, `tar`, and `sha256sum`.
- `curl` and access to GitHub for the first source download.
- Write access to the checkout's `storage/app/rapidyenc/` directory for building, and read access to the library for the processing user.

For Ubuntu/Debian build tools:

```bash
sudo apt update
sudo apt install build-essential cmake curl tar coreutils
```

Check the PHP binary used by your workers:

```bash
php -v
php --ini
php --ri FFI
```

If FFI is missing, install or enable the FFI module for that PHP version. In the CLI PHP configuration, `ffi.enable=preload` permits FFI calls from CLI scripts; `ffi.enable=true` also permits them. Setting the directive alone does not load a missing extension. See the [PHP FFI configuration reference](https://www.php.net/manual/en/ffi.configuration.php).

The supplied build workflow targets Linux hosts. In `auto` mode, web requests and unsupported operating systems use PHP decoding. A library built on the host is not automatically installed in Docker containers.

## Build

From the NNTmux checkout root, run:

```bash
./scripts/build-rapidyenc.sh
```

No output-directory or source-archive arguments are needed. Paths are resolved relative to the script's checkout, not the caller's current directory.

| Artifact | Location relative to the checkout |
| --- | --- |
| Compiled library | `storage/app/rapidyenc/librapidyenc.so` |
| Cached source archive | `storage/app/rapidyenc/rapidyenc-<revision>.tar.gz` |

The script pins an upstream commit and verifies the archive's SHA-256 checksum before extracting it. Subsequent builds reuse the verified archive. It builds a Release library and replaces the existing `.so` atomically only after compilation succeeds. Temporary build files are removed; the source archive and library remain available locally and are ignored by Git.

The script does not install system packages, edit PHP configuration or `.env`, or restart workers.

## Configuration

The defaults are:

```dotenv
YENC_DECODER=auto
YENC_NATIVE_LIBRARY=
```

An unset or blank `YENC_NATIVE_LIBRARY` resolves to the absolute path of `storage/app/rapidyenc/librapidyenc.so` inside this checkout. A non-empty value overrides that path; use an absolute path for a library stored elsewhere. You do not need to populate this setting after using the build script.

| `YENC_DECODER` | Behavior |
| --- | --- |
| `auto` | Uses RapidYenc in supported Linux CLI processes when the library loads and passes its startup check; otherwise uses PHP. A native initialization failure is reported once per process for the library path. |
| `php` | Always selects the PHP backend and bypasses native loading. |
| `native` | Requires the native backend. Initialization failure raises an error instead of selecting PHP. Use this mode only in a supported CLI environment; it also fails in unsupported runtimes such as web requests. |

If Laravel configuration is cached, refresh it after changing application configuration or deploying updated config files:

```bash
php artisan config:cache
```

Restart existing processing workers and the monitor after building, rebuilding or changing decoder settings. Already running processes retain their selected decoder and any loaded library. For a planned restart of tmux processing:

```bash
php artisan tmux:stop
php artisan tmux:start
```

Restart any separate long-running workers that use yEnc decoding as well.

## Confirm the selected decoder in tmux

The main monitor pane shows the selected decoder directly below `Postprocess:`:

```text
Postprocess:       stale for 3 minutes ago
yEnc Decoder:      RapidYenc
```

It displays `PHP` when the PHP backend is selected, including automatic fallback. The line remains visible in modes where the `Postprocess:` line is omitted.

This label comes from the decoder instance resolved by the monitor, not merely the value of `YENC_DECODER`. It describes the monitor's selected backend; it does not inspect every worker or count individual native decode calls. Restart the monitor and workers together after configuration changes so they use the same settings.

## Can the compiled library be shared between machines?

The source is the same, but a compiled `.so` depends on the target operating system, CPU architecture and system libraries. An x86-64 Linux build cannot be used directly on ARM, native Windows or macOS.

The build script uses `BUILD_NATIVE=OFF`. RapidYenc detects the CPU at runtime and chooses an appropriate implementation, so a compatible Linux build is not tied to one particular Intel or AMD processor model. See [RapidYenc's build options](https://github.com/animetosho/rapidyenc#build-options).

Build on each target host to avoid architecture or runtime-library mismatches. Do not assume that a host-built `.so` is compatible with a container's runtime libraries.

## Troubleshooting and rollback

| Symptom | Check or action |
| --- | --- |
| `Missing build prerequisite: cmake` | Install CMake and ensure it is on the build user's `PATH`. |
| Source checksum mismatch | Remove only the archive named in the error and rerun the build to download the pinned source again. Do not bypass verification. A failed build leaves the existing library in place. |
| Monitor shows `PHP` with `auto` | Check `php --ri FFI` using the workers' PHP binary, CLI `ffi.enable`, NTS/Linux support, library permissions and any custom `YENC_NATIVE_LIBRARY` value. Check the configured application log for the native initialization warning. |
| Shared library cannot be loaded | Rebuild on the target host and check that PHP can read the file and that the host has compatible runtime libraries. |
| Monitor has no decoder line or shows the previous selection | Update to code containing the monitor indicator, refresh cached configuration where applicable, and restart the monitor and workers. |

To disable native decoding without deleting the library:

```dotenv
YENC_DECODER=php
```

Refresh cached configuration if used and restart processing. Set the mode back to `auto` and restart again to allow native selection.

## Benchmark on your host

With development dependencies installed, run the supplied benchmark from the checkout root:

```bash
php scripts/benchmark-yenc.php --native="$(pwd)/storage/app/rapidyenc/librapidyenc.so"
```

For a shorter run restricted to 512 KiB articles:

```bash
php scripts/benchmark-yenc.php --size=524288 --native="$(pwd)/storage/app/rapidyenc/librapidyenc.so"
```

The benchmark compares PHP and native decoding using independent synthetic articles, including heavy escaping, strict/tolerant decoding and a mocked NNTP BODY reader. It reports median and range across 11 samples after a warm-up, plus PHP peak memory and Linux process peak RSS. Run it on an otherwise idle host; these measurements do not represent live provider or production throughput.

## Implementation reference

- [Build script](https://github.com/NNTmux/newznab-tmux/blob/master/scripts/build-rapidyenc.sh)
- [Decoder configuration](https://github.com/NNTmux/newznab-tmux/blob/master/config/yenc.php)
- [Decoder selection and fallback](https://github.com/NNTmux/newznab-tmux/blob/master/app/Services/Yenc/DecoderFactory.php)
- [yEnc service](https://github.com/NNTmux/newznab-tmux/blob/master/app/Services/YencService.php)

Related: [Configuration](Configuration), [Console Commands](Console-Commands), [Ubuntu Install Guide](Ubuntu-Install-guide).
