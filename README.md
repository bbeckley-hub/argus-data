# argus-data

Versioned data releases for the **ARGUS** family of genomic surveillance tools
(**A**ntimicrobial **R**esistance **G**enomic **U**nified **S**urveillance).

**Five of seven ESKAPE pathogens live.** Each species CLI is versioned and released
independently against its own data bundle. Every bundle ships as a GitHub release
with a SHA256 checksum sidecar, so installations are verifiable and reproducible.
`https://github.com/bbeckley-hub/argus-data` is the single download endpoint
for all ARGUS command-line tools, present and future.

---

## The ARGUS family

| Product | Organism | Data tag prefix | Current data release | CLI package |
|---|---|---|---|---|
| **SAURUS** | *Staphylococcus aureus* | `saurus-data-` | **v1.1.0** | [`saurus-cli`](https://pypi.org/project/saurus-cli/) |
| **ECLIPSE** | *Escherichia coli* | `eclipse-data-` | **v1.0.0** | [`eclipse-cli`](https://pypi.org/project/eclipse-cli/) |
| **PSEUDA** | *Pseudomonas aeruginosa* | `pseuda-data-` | **v1.2.0** | [`pseuda-cli`](https://pypi.org/project/pseuda-cli/) |
| **ABYSS** | *Acinetobacter baumannii* | `abyss-data-` | **v1.0.0** | [`abyss-db-cli`](https://pypi.org/project/abyss-db-cli/) |
| **KLEOS** | *Klebsiella pneumoniae* | `kleos-data-` | **v1.0.0** | [`kleos-cli`](https://pypi.org/project/kleos-cli/) |
| EMPIRE | *Enterococcus faecium* | `empire-data-` | *planned* | — |
| ENTROPY | *Enterobacter* spp. | `entropy-data-` | *planned* | — |

Umbrella: <https://argus-db.org/>
Orchestrator CLI: [`argus-db-cli`](https://pypi.org/project/argus-db-cli/) — `argus install --all` fetches every live species CLI in one step.

Species web resources:

- SAURUS: <https://saurus-db.org/>
- ECLIPSE: <https://argus-db.org/eclipse/>
- PSEUDA: <https://argus-db.org/pseuda/>
- ABYSS: <https://argus-db.org/abyss/>
- KLEOS: <https://argus-db.org/kleos/>

**New ARGUS data is published in this repository as it is produced.** Releases
are namespaced by tag prefix (`<product>-data-vX.Y.Z`), so each CLI resolves its
own latest data release from this shared repository without interference.
`saurus init` looks for the newest `saurus-data-*` tag; `eclipse init` for
`eclipse-data-*`; and so on.

---

## How releases work

Each data release is a GitHub release in this repository with:

- `<product>-data.zip` — the data bundle (zipped module TSVs; asset name matches the CLI's `DATA_ASSET_NAME` constant)
- `<product>-data.zip.sha256` — SHA256 checksum sidecar
- a release manifest recording the NCBI snapshot date, source datasets, build tools and their versions, and file-level provenance

Tag format: `<product>-data-vMAJOR.MINOR.PATCH`, e.g. `saurus-data-v1.1.0`, `kleos-data-v1.0.0`.

Versioning semantics:

- **MAJOR** — breaking change to the schema (column names, module layout); older CLIs may not read the bundle
- **MINOR** — content update (new genomes, re-typing, corrected annotations); read-compatible with existing CLIs
- **PATCH** — defect fix in the data with no schema or coverage change

Data versioning is fully independent of CLI versioning. A CLI upgrade never forces a data upgrade, and vice versa. `kleos --version`, `eclipse --version`, and their siblings all report both the CLI and data versions.

---

## Installing

### With the CLI (recommended)

```bash
pip install kleos-cli         # or eclipse-cli, saurus-cli, pseuda-cli, abyss-db-cli

kleos init                    # latest kleos-data-* release
kleos init -v 1.0.0           # a specific pinned release
kleos init --force            # reinstall over an existing install
```

Each CLI downloads the release zip, verifies the `.sha256` sidecar, and extracts
it to a writable data directory. Search order (highest priority wins):

1. `--data-dir <path>` (per-command override)
2. `$<SPECIES>_DATA_DIR` environment variable
3. Existing writable install
4. XDG data home (Linux `~/.local/share/kleos`, macOS `~/Library/Application Support/kleos`, Windows `%LOCALAPPDATA%\kleos`)
5. Legacy `~/.kleos/data`
6. `./data` (dev checkout)
7. Bundled inside pip install (`sys.prefix/share/kleos/data`)

A checksum mismatch is always fatal. An install is never performed unverified unless you explicitly pass `--allow-unverified`.

To install all live species via the orchestrator:

```bash
pip install argus-db-cli
argus install --all           # saurus, eclipse, pseuda, abyss, kleos
argus init --all              # refresh data for all installed species
```

### Manual download

```bash
curl -LO https://github.com/bbeckley-hub/argus-data/releases/download/kleos-data-v1.0.0/kleos-data.zip
curl -LO https://github.com/bbeckley-hub/argus-data/releases/download/kleos-data-v1.0.0/kleos-data.zip.sha256
sha256sum -c kleos-data.zip.sha256
unzip kleos-data.zip -d ~/.kleos/data
```

The `--data-dir` flag and the `<SPECIES>_DATA_DIR` env var both let you point
the CLI at a manual install:

```bash
export KLEOS_DATA_DIR=~/.kleos/data
kleos --st 258 --count
```

### Offline install from a local zip

```bash
kleos init -f /path/to/kleos-data.zip          # requires the .sha256 sidecar next to it
kleos init -f /path/to/kleos-data.zip --allow-unverified   # explicit opt-out
```

### Pinning for reproducibility

```bash
export KLEOS_DATA_DIR=/pinned/kleos-v1.0.0
kleos init -v 1.0.0 -o "$KLEOS_DATA_DIR"
kleos --st 258 --count --config query.json
kleos --version   # reports both CLI and data version; record both in your methods
```

---

## What is inside a bundle

Every species bundle follows the same basic architecture: one **master table**
combining typing and metadata for all genomes, plus **long-format gene tables**
kept separate and joined by accession at query time. Species-specific typing
modules vary (see below).

### General layout (KLEOS example, 11 files, 4.8 MB)

| Path | Content |
|---|---|
| `DATA_VERSION.gz` | Release tag, reported by `kleos --version` |
| `master/kleos_master.tsv.gz` | Master table: one row per genome, typing + metadata |
| `mlst/mlst_all.tsv.gz` | Oxford MLST: ST, status, allele profile |
| `capsule/kaptive_all.tsv.gz` | Kaptive KL and OL typing |
| `metadata/kleos_metadata.tsv.gz` | Country, source, host, year, assembly stats |
| `gene_annotations/amr_all.tsv.gz` | Long-format AMR annotations (CARD + MEGARES) |
| `gene_annotations/amr_gene_freq.tsv.gz` | Per-gene frequency catalogue |
| `gene_annotations/vfdb_all.tsv.gz` | Long-format VFDB virulence annotations |
| `gene_annotations/vfdb_gene_freq.tsv.gz` | Per-gene frequency catalogue |
| `gene_annotations/plasmid_all.tsv.gz` | Long-format PlasmidFinder replicon annotations |
| `gene_annotations/plasmid_gene_freq.tsv.gz` | Per-gene frequency catalogue |

Species differ in typing modules and directory naming. SAURUS uses `mrsa/` for
its master and `gene_annotation/` (singular); ECLIPSE uses `master/` and
`gene_annotation/`; PSEUDA and KLEOS use `master/` and `gene_annotations/`
(plural). Each CLI resolves its own paths internally, so you should not
assume the layout across species.

### Per-species summary (current releases)

| Species | Data version | Master rows | Master cols | Main typing modules | Gene modules |
|---|---|---|---|---|---|
| SAURUS | v1.1.0 | 134,273 | 20 | MLST, spa, SCCmec (CGE + RPet), agr, capsule | AMR, VFDB, plasmid |
| ECLIPSE | v1.0.0 | 431,592 | 40 | MLST, CHTyper (FumC/FimH), serotype, phylogroup | AMR, VFDB, plasmid, mutation |
| PSEUDA | v1.2.0 | 59,409 | 43 | Pasteur MLST, PAst O serotype | AMR, VFDB, plasmid |
| ABYSS | v1.0.0 | see release page | see release page | Oxford MLST, IC assignment, Kaptive KL/OCL | AMR, VFDB, plasmid |
| KLEOS | v1.0.0 | 136,069 | 49 | Oxford MLST, Kaptive KL/OL | AMR, VFDB, plasmid |

For file counts, sizes, and detailed column lists, see each release page on
this repository or run `<species> --version` / `<species> --about` after
installing the CLI.

### Gene-annotation denominator note

Gene-annotation tables cover genomes **beyond** the master-table collection in
some species (SAURUS: 98,948 VFDB-annotated, 90,264 AMR-annotated and
86,299 plasmid-annotated assemblies out of 134,273 master rows). Standalone
gene queries resolve in the annotated-universe space; queries that combine a
gene filter with any typing or metadata filter resolve in the master-table
space. The gene-frequency tables report per-module denominators. Missing
annotation means "not annotated in the source dataset", not "gene absent".

---

## Provenance and scope

- Gene annotations derive from static upstream snapshots (SAURUS: Shelenkov
  et al. 2025 pan-GPS; KLEOS: CARD + MEGARES via ABRicate; ECLIPSE: AMRFinderPlus
  + VFDB + PlasmidFinder; PSEUDA: AMRFinderPlus/CARD/ResFinder + VFDB + PlasmidFinder).
  Typing is resolved RefSeq-first, then GenBank. Provenance is recorded per
  file in the release manifest.
- The gene-annotation layer is **static**: it reflects the snapshot date
  recorded in the manifest and is not incrementally extended between releases.
- **Genome sequences and raw reads are not redistributed here.** The bundles
  carry accession lists; users fetch assemblies from NCBI with the `datasets`
  tool or raw reads from the SRA with their client of choice. This keeps every
  release small (tens of MB) and free of redistribution constraints.
- Each bundle is rebuildable from public NCBI data. The full reconstruction and
  curation pipeline for each species ships in the
  [argus-code](https://github.com/bbeckley-hub/argus-code) repository
  (`saurus/`, `eclipse/`, `pseuda/`, `abyss/`, `kleos/` subdirectories), so the
  dataset can be regenerated or independently extended from the snapshot
  recorded in the manifest.

---

## Rebuilding or extending a release

The per-species subdirectories of
[argus-code](https://github.com/bbeckley-hub/argus-code) contain the complete
checkpoint state of each typing pipeline: batch summaries, merged table seeds,
gene-curation chains, and web-resource generators. A fresh clone reproduces
the shipped state with two commands per species:

```bash
cd argus-code/<species>/
bash scripts/restore_seeds.sh
bash scripts/Regenerate_all.sh
```

To extend the dataset with new genomes, follow the HPC scripts in
`<species>/HPC_scripts/README.md`, drop the finished batch into
`<species>/batches/`, and rerun the merge-and-generate chain documented in
`<species>/scripts/README.md`.

---

## Maintenance policy

Data releases follow each species CLI's own cadence: SAURUS is on a
semi-annual schedule; ECLIPSE, PSEUDA, ABYSS, and KLEOS release as new genomes
are typed and validated. Out-of-cycle releases occur when a defect is found.
Releases are archived on Zenodo with a DOI per version (minted for SAURUS;
see each species' release page for the current DOI). Because every master
table is derived entirely from public genome sequences and annotations, the
dataset remains reproducible even if central maintenance lapses.

---

## Citation

If you use a data bundle from this repository, please cite the corresponding
species CLI's publication and the data release DOI:

- **SAURUS:** Beckley B. SAURUS-CLI: a reproducible command-line interface for
  typing-based genome retrieval in *Staphylococcus aureus*. BMC Bioinformatics
  (under review). Data release: saurus-data-v1.1.0,
  <https://github.com/bbeckley-hub/argus-data/releases/tag/saurus-data-v1.1.0>.
  Zenodo: <https://doi.org/10.5281/zenodo.24568725>.
- **ECLIPSE:** see <https://argus-db.org/eclipse/> for current references.
- **PSEUDA:** see <https://argus-db.org/pseuda/>.
- **ABYSS:** see <https://argus-db.org/abyss/>.
- **KLEOS:** see <https://argus-db.org/kleos/>.

Each species' CLI prints the full citation block via `<species> --about`.

---

## License

Data in this repository is released under the same terms as the corresponding
CLI (`saurus-cli`, `eclipse-cli`, `pseuda-cli`, `abyss-db-cli`, `kleos-cli`:
MIT). Upstream annotation datasets (VFDB, CARD/MEGARES via ABRicate, Shelenkov
et al. pan-GPS, PlasmidFinder) remain under their own licenses; the manifest
lists each upstream source per file.

---

## Support

- **Data repository issues:** <https://github.com/bbeckley-hub/argus-data/issues>
- **CLI-specific issues:**
  - SAURUS: <https://github.com/bbeckley-hub/saurus-cli/issues>
  - ECLIPSE: <https://github.com/bbeckley-hub/eclipse-cli/issues>
  - PSEUDA: <https://github.com/bbeckley-hub/pseuda-cli/issues>
  - ABYSS: <https://github.com/bbeckley-hub/abyss-db-cli/issues>
  - KLEOS: <https://github.com/bbeckley-hub/kleos-cli/issues>
- **Orchestrator:** <https://github.com/bbeckley-hub/argus-cli/issues>
- **Contact:** Brown Beckley, University of Ghana Medical School (brownbeckley94@gmail.com)
