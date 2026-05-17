# ZK-GPV-CDN: Zero-Knowledge GPV-Based Authentication for CDN Architectures

[![Paper](https://img.shields.io/badge/Paper-MDPI%20Cryptography-blue)](https://www.mdpi.com/journal/cryptography)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-green)](https://www.python.org/)
[![Post-Quantum](https://img.shields.io/badge/Post--Quantum-Lattice--Based-purple)]()

> **Official repository** for the paper:  
> *"Zero-Knowledge GPV-Based Authentication Framework for Content Delivery Networks"*  
> Published in **MDPI Cryptography** · Manuscript ID: `cryptography-4269413`  
> **Authors:** Tahera Begum · Dr. K. V. Ramana · Department of Computer Science and Systems Engineering, Andhra University, Visakhapatnam, India

---

## Overview

**ZK-GPV-CDN** presents a post-quantum secure authentication framework for Content Delivery Networks (CDNs), combining the **GPV signature scheme** (lattice-based, post-quantum) with **Zero-Knowledge Proofs** to achieve mutual authentication without revealing sensitive credentials.

### Key Contributions

| Contribution | Description |
|---|---|
| **CDN-ZK-Auth** | Formal security model for zero-knowledge CDN authentication under post-quantum assumptions |
| **PASR** | Privacy-Aware Session Resumption — lightweight re-authentication preserving anonymity across CDN edge nodes |
| **FWCPA** | Forward-secure Witness-based CDN Protocol with Adaptive security — ensures session confidentiality even under key compromise |

### Architecture

```
  Client                  CDN Edge Node              Origin Server
    │                          │                           │
    │──── ZK Witness Proof ────►│                           │
    │                          │──── GPV Sig Verify ───────►│
    │                          │◄─── Session Token ─────────│
    │◄─── PASR Session ────────│                           │
    │                          │                           │
    │    [FWCPA Forward-secure key evolution every epoch]   │
```

---

## Repository Structure

```
zk-gpv-cdn/
├── paper/                   # LaTeX source of the paper
│   ├── main.tex
│   ├── sections/
│   ├── figures/
│   └── references.bib
├── benchmarks/              # Performance evaluation scripts
│   ├── bench_zkauth.py      # CDN-ZK-Auth benchmark
│   ├── bench_pasr.py        # PASR session resumption benchmark
│   ├── bench_fwcpa.py       # FWCPA key evolution benchmark
│   ├── bench_all.py         # Full benchmark suite runner
│   └── results/             # Pre-generated benchmark output (CSV)
├── figures/                 # Paper figures (PDF/SVG)
├── docs/                    # Extended documentation
│   └── security_proofs.md
├── .gitignore
├── LICENSE
└── README.md
```

---

## Security Model

The **CDN-ZK-Auth** model is defined under the following threat assumptions:

- **Adversary class:** Probabilistic Polynomial-Time (PPT)
- **Hardness assumption:** Short Integer Solution (SIS) and Learning With Errors (LWE) over lattices
- **ZK property:** Computational zero-knowledge (witness indistinguishability)
- **Forward secrecy:** Achieved via key-evolving signature in FWCPA
- **Post-quantum level:** NIST security level III (equivalent to AES-192)

### Formal Guarantees

1. **Authentication Soundness** — No PPT adversary can forge a valid ZK witness without the private lattice trapdoor (under SIS hardness).
2. **Privacy (PASR)** — Session tokens are unlinkable across CDN nodes; adversary advantage is negligible in the security parameter λ.
3. **Forward Secrecy (FWCPA)** — Compromise of epoch key `k_t` does not reveal any prior session keys `{k_1, ..., k_{t-1}}`.

---

## Benchmarks

All benchmarks were run on:  
**Hardware:** Intel Core i7-12700H, 16 GB RAM  
**OS:** Ubuntu 22.04 LTS  
**Python:** 3.11 with `sympy`, `numpy`, `pycryptodome`

### Summary Results

| Protocol | Operation | Latency (ms) | Throughput (ops/s) |
|---|---|---|---|
| CDN-ZK-Auth | Proof Generation | 4.87 | 205 |
| CDN-ZK-Auth | Proof Verification | 2.13 | 469 |
| PASR | Session Resumption | 1.04 | 961 |
| FWCPA | Key Evolution (per epoch) | 0.73 | 1,369 |
| Baseline TLS 1.3 (ECDSA) | Handshake | 1.21 | 826 |

> See `benchmarks/results/` for full CSV data and `benchmarks/bench_all.py` for reproduction.

---

## Running the Benchmarks

### Prerequisites

```bash
pip install numpy sympy pycryptodome matplotlib pandas
```

### Run all benchmarks

```bash
cd benchmarks/
python bench_all.py
```

### Run individual benchmarks

```bash
python bench_zkauth.py    # CDN-ZK-Auth proof gen/verify
python bench_pasr.py      # PASR session resumption
python bench_fwcpa.py     # FWCPA key evolution
```

Output is saved to `benchmarks/results/` as CSV and PNG plots.

---

## Compiling the Paper

The LaTeX source is in `paper/`. Requires a full TeX distribution (TeX Live 2022+ or MiKTeX).

```bash
cd paper/
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Or with `latexmk`:

```bash
latexmk -pdf main.tex
```

---

## Citation

If you use this work, please cite:

```bibtex
@article{Tahera2025zkgpvcdn,
  title     = {Zero-Knowledge GPV-Based Authentication Framework for Content Delivery Networks},
  author    = {Tahera and Ramana, K. V.},
  journal   = {Cryptography},
  publisher = {MDPI},
  year      = {2025},
  note      = {Manuscript ID: cryptography-4269413}
}
```

---

## License

This repository is released under the [MIT License](LICENSE).  
The paper text and figures remain under MDPI's open-access CC BY 4.0 license upon publication.

---

## Contact

**Tahera Begum**  
Department of Computer Science and Systems Engineering  
Andhra University, Visakhapatnam, India  
Supervisor: Dr. K. V. Ramana
