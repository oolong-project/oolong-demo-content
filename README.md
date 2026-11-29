# Oolong demo content

Demo catalog for [Oolong](https://github.com/oolong-project/oolong), a server for the
[Transparency Exchange API (TEA)](https://github.com/CycloneDX/transparency-exchange-api)
**1.0.0**. It carries the Kauf Bulb and Apache Log4j catalogs from
[Reliza-Demos/conferences-oolong-content-2025-11](https://github.com/Reliza-Demos/conferences-oolong-content-2025-11),
converted to the TEA 1.0.0 content layout that Oolong reads, and Oolong's own releases 26.11.7,
26.11.10 and 26.11.11, with SBOMs in both CycloneDX and SPDX.

Serve it from Oolong with the Helm chart's Git pod (`gitPod.repoUrl`), or mount the checkout as
`CONTENT_DIR`. Build and run instructions are in the Oolong README.

## Catalog

| Product | Releases | Components |
|---|---|---|
| Kauf Bulb | BLF10-1m-1.95, BLF10-1m-1.96, BLF10-4m-1.95, BLF10-4m-1.96 | Kauf Bulb Firmware 1.95 / 1.96, Kauf Bulb Hardware BLF10 / BLF10-4m |
| Apache Log4j2 | 2.25.0, 2.25.1 | Apache Log4j API, Apache Log4j Core |
| Apache Log4j2 Core | 2.25.0, 2.25.1 | Apache Log4j Core |
| Oolong | 26.11.7, 26.11.10, 26.11.11 | Oolong Server 26.11.2 / 26.11.3, Oolong Helm Chart 0.1.1 / 0.1.3 / 0.1.4, alpine/git 2.54.0 |

Artifacts are the published CycloneDX SBOMs and hardware BOMs. Each one is referenced by URL
with its checksum, and linked (`distributionIds`) to the firmware images or JARs it describes.
The Kauf Bulb BOMs are kept in this repository under `sbom/kauf-bulb/`; their URLs are pinned
to the commit that added them, so a file can't change under its checksum. Merge changes here
with a merge commit or rebase, not a squash, so pinned commits stay on `main`.

Each Oolong release has the components its release OBOM pins: the `oolong-server` image, the
`oolong` Helm chart and the `alpine/git` image the chart's Git pod runs. Component releases are
shared where versions repeat (26.11.10 and 26.11.11 both use oolong-server 26.11.3; all three
use alpine/git 2.54.0). Each component release has one SBOM artifact with two formats,
CycloneDX 1.7 JSON and SPDX 3.0.1 JSON-LD, kept under `sbom/oolong/<release>/` for the release
that first uses it. Both were generated with [cdxgen](https://github.com/cdxgen/cdxgen)
13.8.0 from the pinned digests (linux/amd64 for the images). The only edit afterwards replaces
the root component's purl with its canonical `pkg:oci` form and adds the root's SHA-256 to the
CycloneDX file.

## Layout

```
products/<name>/product.yaml
products/<name>/releases/<version>/release.yaml
products/<name>/releases/<version>/collections/<n>.yaml
components/<name>/component.yaml
components/<name>/releases/<version>/release.yaml           # distributions
components/<name>/releases/<version>/collections/<n>.yaml   # artifact revisions per collection version
artifacts/<uuid>/v<n>.yaml                                  # one file per artifact revision
sbom/<product>/...                                          # BOM files the artifacts point at
```

Dates are UTC RFC 3339. Collections reference artifacts as `{uuid, version}`.

## Demo TEIs

The TEIs use the domain `oolong.demo.rearmhq.com`. TEI discovery reads
`https://oolong.demo.rearmhq.com/.well-known/tea`, so these resolve once the demo is served
there. A `purl` TEI carries the Package URL Base64URL-encoded without padding, as TEA 1.0.0
requires.

| TEI | Resolves to |
|---|---|
| `tei://oolong.demo.rearmhq.com/uuid/9485fbc9-aa7d-4c26-95c9-d5a8ccb1c073` | Kauf Bulb BLF10-1m-1.95 |
| `tei://oolong.demo.rearmhq.com/asin/B09D6HR559` | all four Kauf Bulb releases |
| `tei://oolong.demo.rearmhq.com/uuid/ff08fa6a-1df9-4ab7-b3ec-e02837845a06` | Apache Log4j2 2.25.0 |
| `tei://oolong.demo.rearmhq.com/purl/cGtnOm1hdmVuL29yZy5hcGFjaGUubG9nZ2luZy5sb2c0ai9sb2c0ai1jb3JlQDIuMjUuMA` (`pkg:maven/org.apache.logging.log4j/log4j-core@2.25.0`) | Apache Log4j2 Core 2.25.0 |
| `tei://oolong.demo.rearmhq.com/purl/cGtnOmdpdGh1Yi9hcGFjaGUvbG9nZ2luZy1sb2c0ajI` (`pkg:github/apache/logging-log4j2`) | both Apache Log4j2 releases |
| `tei://oolong.demo.rearmhq.com/uuid/ccbb4aaa-181e-4e1c-9c63-9cb53bfe87e5` | Oolong 26.11.11 |
| `tei://oolong.demo.rearmhq.com/purl/cGtnOmdpdGh1Yi9vb2xvbmctcHJvamVjdC9vb2xvbmdAMjYuMTEuMTE` (`pkg:github/oolong-project/oolong@26.11.11`) | Oolong 26.11.11 |
| `tei://oolong.demo.rearmhq.com/uuid/f62624a2-883f-4a7b-adc4-555ade6665d7` | Oolong 26.11.10 |
| `tei://oolong.demo.rearmhq.com/uuid/c7945ad0-284f-40c1-8886-cc041c9c5767` | Oolong 26.11.7 |
| `tei://oolong.demo.rearmhq.com/purl/cGtnOmdpdGh1Yi9vb2xvbmctcHJvamVjdC9vb2xvbmc` (`pkg:github/oolong-project/oolong`) | all three Oolong releases |

With [ReARM CLI](https://github.com/relizaio/rearm-cli) 26.11.6 or later (TEA 1.0.0 client):

```bash
rearm tea full_tea_flow --tei tei://oolong.demo.rearmhq.com/uuid/9485fbc9-aa7d-4c26-95c9-d5a8ccb1c073
rearm tea full_tea_flow --tei tei://oolong.demo.rearmhq.com/asin/B09D6HR559
```

A TEI that resolves to several product releases asks which one to show, so run it in a
terminal.

Discovery by PURL works against the server directly
(`https://oolong.demo.rearmhq.com/v1.0.0/discovery?purl=<url-encoded PURL>`). The Log4j product
releases carry each PURL from their `purl` TEIs as a `PURL` identifier too, so these resolve:

| PURL | Resolves to |
|---|---|
| `pkg:maven/org.apache.logging.log4j/log4j-core@2.25.0` | Apache Log4j2 Core 2.25.0 |
| `pkg:maven/org.apache.logging.log4j/log4j-core@2.25.1` | Apache Log4j2 Core 2.25.1 |
| `pkg:maven/org.apache.logging.log4j/log4j-core` | both Apache Log4j2 Core releases |
| `pkg:github/oolong-project/oolong@26.11.11` | Oolong 26.11.11 |
| `pkg:github/oolong-project/oolong@26.11.10` | Oolong 26.11.10 |
| `pkg:github/oolong-project/oolong@26.11.7` | Oolong 26.11.7 |
| `pkg:github/oolong-project/oolong` | all three Oolong releases |
| `pkg:github/apache/logging-log4j2` | both Apache Log4j2 releases |

## Changes from the 2025-11 conference content

- TEA 1.0.0 layout: one file per artifact revision, `mediaType` (was `mimeType`), `createdDate`
  and `belongsTo` on collections, releases naming their product or component, a
  `distributionId` on every distribution, and `tei://` identifiers (were `urn:tei:`).
- The two Kauf Bulb hardware BOM checksums were for CRLF copies of the files. They now match
  the bytes served. The Kauf Bulb BOMs, first served from `taleodor/kauf-bulb-boms`, now live
  in this repository under `sbom/kauf-bulb/`, with URLs pinned to a commit.

## License

[MIT](LICENSE)
