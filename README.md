# sci-rust-wheels

Prebuilt Python wheels for the scientific Rust extensions used across the
Synapse / Loom node ecosystem (bio-imaging readers, image processing, UMAP,
cheminformatics). Wheels are published as GitHub Release assets, built for
**macOS** (arm64 + x86_64), **Windows** (x86_64), and **Linux** (manylinux2014
x86_64) on **Python 3.12–3.14**.

## Packages

| Package | What it is |
|---|---|
| `oir_reader_rs` | Olympus OIR microscopy image reader |
| `ims_reader_rs` | Imaris IMS reader (pure-Rust HDF5, no system libhdf5) |
| `image_process_rs` | 2D image processing |
| `image_process_3d_rs` | 3D image processing |
| `umap-rs-py` | UMAP + KNN dimensionality reduction |
| `sdfrust` | Fast SDF / MOL2 / XYZ chemical-structure parser |
| `vina_rust` | AutoDock Vina molecular docking in Rust |

## Install

Point pip at a release's asset page; pip selects the wheel matching your OS +
Python automatically:

```bash
pip install oir_reader_rs image_process_rs umap-rs-py sdfrust vina_rust \
  --find-links https://github.com/m00zu/sci-rust-wheels/releases/expanded_assets/rust-v0.1.0
```

Install any subset the same way. Linux wheels are `manylinux2014`, so they work
across modern distros, not just one glibc version.

## Releases

Each `rust-v*` release contains the full matrix of wheels (≈84 files: 7 packages
× the supported OS/Python combinations). See the
[Releases](https://github.com/m00zu/sci-rust-wheels/releases) page.
