# blood-pressure

[![CI](https://github.com/jarohull-ai/blood-pressure/actions/workflows/ci.yml/badge.svg)](https://github.com/jarohull-ai/blood-pressure/actions/workflows/ci.yml)
[![Blood](https://img.shields.io/badge/Built%20for-Blood%20v0.0.26-c41e3a?style=flat-square)](https://github.com/anomalyco/blood)
[![Pure Blood](https://img.shields.io/badge/Pure%20Blood-0%20FFI-16a34a?style=flat-square)](blood_pressure/package.blood)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/status-experimental%20pre--alpha-orange?style=flat-square)](#limitations--honest-boundaries)

**Blood Pressure measures the host capability pressure of a [Blood](https://github.com/anomalyco/blood) project.**

It answers one concrete question: **what can this Blood workspace actually touch on the host, and through which `Dep.caps`, `allow_ffi`, `allow_callbacks`, or transitive `Grant` (`via`) paths?**

> **Important:** Blood Pressure is a **capability surface measurement tool — NOT a code security audit**. A low pressure index does not prove code is bug-free, and a high pressure index only reflects declared/effective host authority. In this version, the `"signature"` field in JSON statements is intentionally `null` (unsigned).

---

## What It Reads & Reports

Blood Pressure parses `workspace.blood` (supporting explicit member paths, `pkg/*`, and `pkg/**` globs while skipping hidden and build-artifact directories), every member's `package.blood`, and `package.lock` if present.

For each package it outputs (in `--format text` or `--format json`):
- `declared_caps` — explicit list, or **`UNRESTRICTED (caps omitted -> all 10 host caps)`** (an omitted `caps` field is **never** reported as `caps: []`)
- `test_caps` — reported separately from production `caps`
- `effective_caps` — after applying `Dep.caps`, `package.lock`, and transitive `Grant`s
- `cap_via` — the exact provenance path (`self`, `app -> dep (Dep.caps)`, `grant: a -> b`)
- `allow_ffi` & `ffi_via` — own `ffi:` blocks, `Dep.allow_ffi`, `Grant.allow_ffi`
- `allow_callbacks` & `callback_via` — native callbacks allowed into Blood

---

## Capability Pressure Index (Transparent Formula)

Every report prints the exact breakdown of all 6 countable components — never hiding behind an opaque score:

| Component | Weight | Why it counts |
|---|---:|---|
| Unrestricted packages (omitted `caps`) | `× 20` | Omitting `caps` locally grants all 10 host capabilities |
| FFI-enabled packages (`ffi:` / `allow_ffi`) | `× 15` | Native C/FFI code runs with full process privileges |
| Allowed native callbacks (`allow_callbacks`) | `× 5` | Native code invoking Blood callbacks |
| Transitive grants (`Grant { via: [...] }`) | `× 4` | Authority delegated across dependency hops |
| Effective host capabilities (`.Fs`, `.Net`, ...) | `× 2` | Each effective host capability granted to a package |
| Test-only extra capabilities (`test_caps`) | `× 1` | Extra host capabilities active during `blood test` |

---

## Sample Reports on Real Blood Projects

### 1. [`jfp-blood`](https://github.com/jarohull-ai/jfp-blood)

```text
Blood Pressure — Capability Pressure Report (schema v1)
Root: ./jfp-blood  workspace=true  lockfile=false

Package: jfp (local:jfp)
  declared_caps:   []
  test_caps:       [.Clock, .Env, .Fs, .Process]
  effective_caps:  []
  allow_ffi:       false
  allow_callbacks:

Package: jfp_sensor (local:jfp_sensor)
  declared_caps:   []
  test_caps:       [.Clock]
  effective_caps:  []
  allow_ffi:       false
  allow_callbacks:

Package: agent_demo (local:agent_demo)
  declared_caps:   []
  test_caps:       [.Clock, .Fs]
  effective_caps:  []
  allow_ffi:       false
  allow_callbacks:

Package: jfp_ipc (local:jfp_ipc)
  declared_caps:   [.Clock, .Env, .Fs, .Net, .Stdio]
  test_caps:       []
  effective_caps:  [.Clock, .Env, .Fs, .Net, .Stdio]
    - .Clock via self
    - .Env via self
    - .Fs via self
    - .Net via self
    - .Stdio via self
  allow_ffi:       false
  allow_callbacks:

Capability Pressure Index: 17
  (Measurement of host capability surface — NOT a code security audit)
  - unrestricted packages (omitted caps): 0 x 20 = 0
  - FFI-enabled packages:                 0 x 15 = 0
  - native callbacks allowed:             0 x 5 = 0
  - transitive grants:                    0 x 4 = 0
  - effective host capabilities:          5 x 2 = 10
  - test-only extra capabilities:         7 x 1 = 7
```

### 2. [`jfp-gatekeeper`](https://github.com/jarohull-ai/jfp-gatekeeper)

```text
Blood Pressure — Capability Pressure Report (schema v1)
Root: ./jfp-gatekeeper  workspace=true  lockfile=false

Package: jfp_gatekeeper (local:gatekeeper)
  declared_caps:   [.Env, .Net, .Stdio]
  test_caps:       []
  effective_caps:  [.Env, .Net, .Stdio]
    - .Env via self
    - .Net via self
    - .Stdio via self
  allow_ffi:       false
  allow_callbacks:

Package: motion (external)
  declared_caps:   []
  test_caps:       []
  effective_caps:  []
  allow_ffi:       false
  allow_callbacks:

Package: ui (external)
  declared_caps:   []
  test_caps:       []
  effective_caps:  []
  allow_ffi:       true
    ffi_via:       jfp_gatekeeper -> ui (Dep.allow_ffi)
  allow_callbacks:

Package: ui.tokens (external)
  declared_caps:   []
  test_caps:       []
  effective_caps:  []
  allow_ffi:       false
  allow_callbacks:

Capability Pressure Index: 21
  (Measurement of host capability surface — NOT a code security audit)
  - unrestricted packages (omitted caps): 0 x 20 = 0
  - FFI-enabled packages:                 1 x 15 = 15
  - native callbacks allowed:             0 x 5 = 0
  - transitive grants:                    0 x 4 = 0
  - effective host capabilities:          3 x 2 = 6
  - test-only extra capabilities:         0 x 1 = 0
```

---

## Usage & Statement Verification (`verify`)

### Build and test
```sh
blood check blood_pressure/
blood lint  blood_pressure/
blood test  blood_pressure/
blood build blood_pressure.main -o ./blood-pressure
```

### Measure a project (text or JSON)
```sh
./blood-pressure /path/to/project
./blood-pressure /path/to/project --format json > statement.json
```

### Verify a saved JSON statement (CI drift gate)
Recomputes effective capabilities from scratch and compares against `statement.json`. Exits `0` on exact match and **`1`** (non-zero) with a full diff list on any mismatch:
```sh
./blood-pressure verify statement.json /path/to/project
```

The JSON statement includes `"signature": null` as a reserved slot for future cryptographic signing; statements in v1 are unsigned.

---

## Limitations & Honest Boundaries

- **Capability measurement, not a security audit:** Blood Pressure inspects manifests (`workspace.blood`, `package.blood`, `package.lock`). It does **not** audit `.blood` source code, C/FFI libraries, or compiler soundness.
- **Caller-passed services:** In Blood `v0.0.26`, `caps: []` prevents a package from providing host layers like `std.sys.SystemFs` itself, but does not prevent a caller from passing a host service into a function that requests `needs { std.sys.Fs }`.
- **Omitted `caps` on workspace members:** Per Blood `v0.0.26` rules, a local workspace member that omits `caps` has all 10 host capabilities even if a parent specifies `Dep.caps: []`. Blood Pressure reports such members conservatively as `UNRESTRICTED`.
- **Unsigned statements:** `"signature"` is `null` in v1.
- **Pre-alpha target:** Built and tested against Blood `v0.0.26`.

---

## License

MIT License — Copyright (c) 2026 Jarosław Kuchta. See [LICENSE](LICENSE).
