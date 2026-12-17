<p align="center">
  <a href="https://gridkitchen.pnnl.gov/"><img src="assets/grid-kitchen.png" alt="Grid Kitchen" width="320"></a>
</p>

# Grid Kitchen model issues

This is where to report errors and issues in the distribution feeder models you download from the [Grid Kitchen portal](https://gridkitchen.pnnl.gov/).

**[Report an issue »](https://github.com/Grid-Kitchen/model-issues/issues/new/choose)**

## What to report here

| Category | Use it for |
|---|---|
| [Model data error](https://github.com/Grid-Kitchen/model-issues/issues/new?template=1-model-data-error.yml) | Wrong or missing values: line impedances, transformer ratings, loads, phasing, voltages, coordinates |
| [Topology / connectivity](https://github.com/Grid-Kitchen/model-issues/issues/new?template=2-topology-connectivity.yml) | Islands, unexpected loops, wrong switch states, phasing mismatches, multi-feeder boundaries |
| [Conversion / simulation failure](https://github.com/Grid-Kitchen/model-issues/issues/new?template=3-conversion-simulation.yml) | The model fails to load, convert, or solve, for example after export to OpenDSS |
| [Portal / download / metadata](https://github.com/Grid-Kitchen/model-issues/issues/new?template=4-portal-download-metadata.yml) | Checksum mismatches, broken downloads, or listing details that don't match the file |

## Before you report

1. **Search existing issues** for your feeder ID, e.g. [`WA-AA-01`](https://github.com/Grid-Kitchen/model-issues/issues?q=WA-AA-01). Someone may have reported it already. If they have, add a 👍 or a comment instead of opening a duplicate.
2. **Note the model's published date** from the portal. Models are republished over time, so the date tells us which version you used.
3. **Verify the SHA-256 checksum** of your download against the one on the portal:
   ```bash
   # Linux / macOS
   sha256sum <file>          # or: shasum -a 256 <file>
   ```
   ```powershell
   # Windows PowerShell
   Get-FileHash <file> -Algorithm SHA256
   ```

## Finding your feeder ID

Each feeder on the portal has an ID. There are two formats:

| Source | Format | Example |
|---|---|---|
| PNNL | `{state}-{substation}-{feeder}` | `WA-AA-01` |
| NLR | `{state}-{feeder}` | `CA-001` |

If an issue affects several feeders, list all of their IDs.

## What makes a good report

- **Element identifiers.** Give the CIM `mRID` and/or name of each affected element, so we can find it without searching the whole model.
- **Expected value with a source.** "r1 should be ≈0.306 Ω/km per the 336 kcmil ACSR datasheet" is much more useful than "r1 looks wrong."
- **A minimal reproduction.** For simulation failures, include the shortest script that shows the problem, and paste the full error output.
- **Tool versions.** For example OpenDSS / OpenDSSDirect.py, the export notebook, and Python.

## Data sensitivity

This repository is **public**. Do not post confidential or proprietary utility data, credentials, or anything you are not allowed to share. Small excerpts of the public Grid Kitchen model files are fine.

## Issue lifecycle

| Label | Meaning |
|---|---|
| `status: triage` | New report; a maintainer will review it |
| `status: needs-info` | We need more detail from the reporter |
| `status: confirmed` | Reproduced; a fix is planned |
| `status: fixed` | Fixed in a newly published model (check the portal's published date) |
| `status: wont-fix` | Will not be changed; the reason is given in a comment |
| `status: duplicate` | Already tracked in another issue |

Labels are defined in [`.github/labels.yml`](.github/labels.yml) and synced automatically.

## Related repositories

This repository covers the **models themselves**. Report bugs in Grid Kitchen tools in their own repositories:

- [grid-reducer](https://github.com/Grid-Kitchen/grid-reducer)
- [grid-meta](https://github.com/Grid-Kitchen/grid-meta)
- [tutorials](https://github.com/Grid-Kitchen/tutorials)

---

The Grid Kitchen Portal is managed and supported by [Pacific Northwest National Laboratory](https://www.pnnl.gov/).
