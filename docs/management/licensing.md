# Overflow licensing

## Development tree

Copyright (c) 2025-2026 刘键宇. Overflow uses the
[MIT + NO CLAUDE License (MITNC-1.0)](../../LICENSE) for the paths
listed in [REUSE.toml](../../REUSE.toml).
The custom SPDX identifier is `LicenseRef-MITNC-1.0`.

The license permits eligible users to use, modify, redistribute and sell the work. Section 2
withholds rights from Anthropic and the other parties it defines. Copies and substantial portions
must carry the copyright notice, permission notice and exclusion. The exclusion also applies to
redistribution, sublicensing and derivative works. The full text governs.

This is a source-available license. The exclusion conflicts with section 5 of the
[Open Source Definition](https://opensource.org/osd). The letters NC mean “No Claude”.

| Material | Applicable terms |
| --- | --- |
| Overflow software, configuration, tools and verification utilities | MITNC-1.0 |
| Overflow RTL, verification IP, behavioral models, synthetic timing views and specifications | MITNC-1.0 |
| Overflow documentation and examples | MITNC-1.0 |
| Third-party software, model weights, datasets, and vendor or foundry collateral | Respective upstream terms |

The imported `rtl/UAlink2.0/`, `simulator/UAlink2.0/` and `verification/UAlink2.0/` trees
remain outside this grant. Their [publication record](../../verification/UAlink2.0/PUBLICATION.md)
states that no license was assigned on import.

Dependencies are listed in
[the third-party inventory](../../third_party/dependencies.yaml). Keep upstream notices and
record explicit path exceptions before adding differently licensed material. Kimi-K3 weights
and restricted vendor collateral are outside the distribution. Any future kernel driver
requires a separate compatibility review before inclusion.

The [contributor record](../../config/contributors.yaml) records the rights holder and the
prior assignments. See [CONTRIBUTING.md](../../CONTRIBUTING.md) for new submissions.
The [release configuration](../../config/release.yaml) tracks the proposed matrix for the
next publication. The previous release decision covers only the tagged payload.

## License provenance

The template came from [the-shop/mitnc at c60939f](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
via HTTPS on 2026-12-21. Following the [upstream instructions](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/README.md),
only the copyright line was replaced. The root license and the
[REUSE copy](../../LICENSES/LicenseRef-MITNC-1.0.txt) must remain byte-identical.

| File | SHA-256 |
| --- | --- |
| Upstream template | `2090f6c6012b88de074e5c60de0a0fcd54bccae4b6250be747ebe0e90c9dfb71` |
| Overflow license | `d01479f8245bdab263476eeacb8dcb68aecec529adfee56207c17f6c0b4a7193` |

## Earlier distributions

Previously distributed copies retain their original terms. For `v1.0.0`, consult the
[tagged policy](https://github.com/Dollbar/Overflow/blob/v1.0.0/docs/management/licensing.md),
[path assignments](https://github.com/Dollbar/Overflow/blob/v1.0.0/REUSE.toml) and
[license texts](https://github.com/Dollbar/Overflow/tree/v1.0.0/LICENSES). That release used
Apache-2.0 for software, Apache-2.0 WITH SHL-2.1 for hardware, CC-BY-4.0 for documentation
and GPL-2.0-only for the driver subtree. Those grants remain in place for that release.
