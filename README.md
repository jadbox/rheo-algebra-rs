# rheo-algebra

[![Crates.io](https://img.shields.io/crates/v/rheo-algebra.svg)](https://crates.io/crates/rheo-algebra)
[![Documentation](https://docs.rs/rheo-algebra/badge.svg)](https://docs.rs/rheo-algebra)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT)

Reusable algebra, geometry, discrete-topology, and offline-solver primitives
for the Rheo engine family. This crate is deliberately independent of Bevy,
wgpu, and any runtime: it is the math and material seam under
[dzog3d](https://github.com/jadbox/dzog3d), and it is also consumed by the
Rheo reasoning tooling.

## Install

```toml
[dependencies]
rheo-algebra = "0.2"
```

```bash
cargo add rheo-algebra
```

## Example

```rust
use rheo_algebra::{FieldFrame, Pga3};

// A Euclidean rotor by axis-angle; sandwich rotates vectors by +angle
// (right-hand rule) about the axis.
let rotor = Pga3::rotor([0.0, 1.0, 0.0], std::f32::consts::FRAC_PI_2).unwrap();
let frame = FieldFrame::new(3, [0.0; 3], 1.0, rotor).unwrap();
let world = frame.to_world([1.0, 0.0, 0.0]); // rotated +X axis

// Camera orientation motor for a yaw/pitch rig:
let motor = FieldFrame::look_motor(/* yaw */ 0.7, /* pitch */ -0.2).unwrap();
let gpu = FieldFrame::new(3, [1.0, 2.0, 3.0], 0.25, motor).unwrap().to_gpu();
assert_eq!(gpu.motor.len(), 16);
```

## Modules

| Module | Contents |
|---|---|
| `pga` | `Cℓ(3,0,1)` motors, planes, Plücker lines/rays, 2D `d_z = 0` section |
| `cl4` | `Cℓ(4,0)` multivectors, bivectors, rotors |
| `cga` | minimal conformal point/sphere query and operation cost |
| `frame` | shared `FieldFrame` and fixed-layout `GpuFieldFrame` |
| `idempotent` | projector/idempotent predicate |
| `material` | shared `MaterialSection`: Fresnel, impedance, extinction, refraction |
| `sparse` | deterministic CSR assembly, SpMV, rank, product |
| `hodge` | chain complex, boundary/incidence, Betti numbers, `∂∂ = 0`, serde |
| `spectral` | linear-operator trait, Rayleigh quotient, power iteration |
| `groupoid` | finite groupoid/arrow composition |
| `graph` | compact runtime adjacency and components |
| `control` | `PerturbationSignal` |

## Feature gates

None of these are runtime dependencies. They exist for offline work, oracles,
and benchmarks; each is tested on its own.

| Feature | Crates | Use |
|---|---|---|
| `reference` | `clifford` 0.3 | GA oracle only, never a GPU buffer |
| `small-dense` | `nalgebra` 0.35 | small fixed dense convenience |
| `dense` | `faer` 0.24 | offline dense eigen/SVD |
| `sparse` | `sprs` 0.11 (`serde`) | sparse assembly/operators |
| `topology` | `dexterior` 0.4, `petgraph` 0.8 | DEC prototype, graph tooling |
| `offline` | `dense` + `sparse` + `rayon` + `rustfft` | offline spectral work |

`dexterior` pins `nalgebra` 0.32; `small-dense` uses 0.35. Both can appear in the
lockfile when those features are combined; neither is linked into a GPU frame loop.

## Dependency law

- Runtime GPU buffers use only fixed `#[repr(C)]` POD types (`Pga3`, `Cl4_0`,
  `FieldFrame`, …). Do not upload generic library types, dynamic matrices, or
  sparse structures.
- `clifford`, `faer`, `sprs`, `dexterior`, and `petgraph` stay behind the
  features above. They do not run in a frame loop.
- The crate has no Bevy or wgpu dependency.

## Status

Extracted from the dzog3d workspace (2026-12-07) as a standalone, publishable
crate. The in-house fixed `Pga3` is the runtime GA implementation;
`clifford` remains an oracle for the bake-off, `faer` is used for dense
eigen/SVD, `sprs` for assembly, and the custom cubical complex for topology.
Evidence and selection rationale live in the dzog3d repository's ledgers.

```bash
cargo test
cargo test --features reference --lib
cargo bench --features reference,small-dense,dense,sparse,topology
```

## License

Dual-licensed under MIT or Apache-2.0, at your option. See
[LICENSE-MIT](LICENSE-MIT) and [LICENSE-APACHE](LICENSE-APACHE).
