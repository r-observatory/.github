# R Observatory

Tracking what is happening on CRAN and Bioconductor: the incoming queue, package changes, downloads from eight channels, code metrics, test coverage, security advisories, and metadata. The data is published as SQLite databases, attached to GitHub releases. Most are updated daily or more often.

**[observe.rstats.dev](https://observe.rstats.dev/)**

## The database

- [data](https://github.com/r-observatory/data), the databases of every pipeline below merged into one, daily. Its README lists all the tables and has the download commands for R, Python, and the shell.

If you need one subject only, take the smaller database from its own repository. Each README says how.

## Downloads

One repo per channel. All count per package except copr-downloads. The channels count different things, so do not compare their numbers with each other.

- [cran-downloads](https://github.com/r-observatory/cran-downloads), daily downloads from Posit's CRAN mirror
- [bioconductor-downloads](https://github.com/r-observatory/bioconductor-downloads), monthly Bioconductor downloads
- [r2u-downloads](https://github.com/r-observatory/r2u-downloads), r2u, CRAN as Ubuntu binaries, daily counts published monthly
- [conda-forge-downloads](https://github.com/r-observatory/conda-forge-downloads), R packages on conda-forge, daily counts published monthly
- [bioconda-downloads](https://github.com/r-observatory/bioconda-downloads), R and Bioconductor packages on bioconda, daily counts published monthly
- [copr-downloads](https://github.com/r-observatory/copr-downloads), Fedora COPR, per Fedora release and architecture
- [autoobs-downloads](https://github.com/r-observatory/autoobs-downloads), autoCRAN on the openSUSE Build Service
- [c2d4u-downloads](https://github.com/r-observatory/c2d4u-downloads), the Launchpad c2d4u PPAs for Ubuntu, updated monthly. The PPAs have had no new packages since February 2024

## Catalog

- [cran-metadata](https://github.com/r-observatory/cran-metadata), check results, authors, and links of CRAN packages
- [bioconductor-metadata](https://github.com/r-observatory/bioconductor-metadata), the Bioconductor catalog and release lineage
- [cran-archive](https://github.com/r-observatory/cran-archive), packages removed from CRAN, with archival dates
- [cran-queue](https://github.com/r-observatory/cran-queue), hourly snapshots of the CRAN incoming queue
- [cran-feed](https://github.com/r-observatory/cran-feed), new, updated, and removed CRAN packages, every six hours
- [cran-task-views](https://github.com/r-observatory/cran-task-views), which packages are and were in each CRAN task view
- [cran-subjects](https://github.com/r-observatory/cran-subjects), subjects and community collections of CRAN packages
- [osv-advisories](https://github.com/r-observatory/osv-advisories), security advisories for R packages
- [r-base](https://github.com/r-observatory/r-base), R itself: its releases, its own packages, R Core, and commits

## Code and quality

- [cran-code-metrics](https://github.com/r-observatory/cran-code-metrics), per-version code and quality metrics, with per-file churn
- [bioc-code-metrics](https://github.com/r-observatory/bioc-code-metrics), the same for Bioconductor releases
- [cran-coverage](https://github.com/r-observatory/cran-coverage), test coverage computed with covr in a deterministic environment
- [vcs-signals](https://github.com/r-observatory/vcs-signals), the source repository behind each package, and its activity over time

## Tooling

- [rpkg-analyzer](https://github.com/r-observatory/rpkg-analyzer), a hermetic static analyzer for R package source trees
- [robservatory](https://github.com/r-observatory/robservatory), shared utilities used across the pipelines

## Citing

How to cite the site, and the packages it measures:
[how to cite](https://observe.rstats.dev/about#run).

## License

The code is proprietary; see the LICENSE file of the repository where it has one. The data is drawn from CRAN, Bioconductor, and the other sources each README names, and their terms apply.

## Feedback

Found a bug, a wrong number, or a missing package? Report it at [r-observatory/feedback](https://github.com/r-observatory/feedback/issues/new/choose). All feedback about R Observatory, the site, the data, and the pipelines, is tracked in one place.
