# KFE-118: An Activation-Product Catalogue of First-Wall and Structural Materials under 14 MeV Loading

- **Paper:** [10.5281/zenodo.24613590](https://doi.org/10.5281/zenodo.24613590)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [hyperion-activation](https://github.com/KronosFE/hyperion-activation), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> A fusion machine pays for its neutrons in the activation of the materials that catch them, and the design question is never whether a first wall becomes radioactive but which radionuclides form, how long they persist, and what they set for handling and for waste. This original record is a public-baseline catalogue of that activation, grounded entirely in established public nuclear data. The Hyperion breeder is a compact spherical tokamak whose mission is tritium breeding, which is to say it is first a bright 14.1 MeV neutron source: at the public canon design point it runs a fusion power of 85.04 MW at a gain of 3.076 and a plasma current of 9.66 MA, and about 0.800 of that power (67.79 MW) leaves as DT neutrons. The fast field drives threshold reactions, (n,p), (n,alpha) and (n,2n), while the moderated field it generates drives (n,gamma) capture, and between them they make a small and well-characterised set of radionuclides in reduced-activation ferritic-martensitic steel, tungsten, silicon carbide, copper alloys and vanadium alloys. The catalogue sets out the dominant channels, the key nuclides with their half-lives and gamma lines, the relay that governs the shutdown dose as a component cools, from Mn-56 at 2.58 h through Mn-54 at 312 d to Co-60 at 5.27 yr, and the few long-lived nuclides, bred mostly from trace cobalt, niobium, nickel and molybdenum, that decide the waste class. The design point it makes is that reduced-activation material choice, not shielding, keeps the long tail short. All activation and decay data are cited to ENDF/B-VIII.0, the FENDL and IRDFF-II libraries, and the NNDC and DDEP decay evaluations. The material-class ranking and the times to clearance are clearly-labelled illustrative figures from the public literature, not Kronos component inventories. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim; the activation discussed is a property of its neutron economy. Public baseline only: no financial, supply-chain, intellectual-property, or internal material-composition content.

## What is in this repository

| Path | Contents |
|---|---|
| [`an-activation-product-catalogue-of-first-wall-and-structural.pdf`](an-activation-product-catalogue-of-first-wall-and-structural.pdf) | The paper, print-clean PDF |
| [`an-activation-product-catalogue-of-first-wall-and-structural.html`](an-activation-product-catalogue-of-first-wall-and-structural.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-118%20%E2%80%94%20activation-product-catalogue-first-wall-structural/an-activation-product-catalogue-of-first-wall-and-structural.html)) |
| [`KFE-118_package/`](KFE-118_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-118_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-118_LICENSE-DATA`](KFE-118_package/KFE-118_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-118_package
sh KFE-118_verify.sh       # check every file against its SHA-256 checksum
sh KFE-118_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-118_REPRODUCE.md`](KFE-118_package/KFE-118_REPRODUCE.md).
Provenance and validation: [`KFE-118_PROVENANCE.md`](KFE-118_package/KFE-118_PROVENANCE.md).
Field definitions: [`KFE-118_DATA_DICTIONARY.md`](KFE-118_package/KFE-118_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *An Activation-Product Catalogue of First-Wall and Structural Materials under 14 MeV Loading*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24613590

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
