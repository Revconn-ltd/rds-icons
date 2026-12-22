# RDS Icons: fork work plan

## Baseline and upstream

- Repository: Revconn-ltd/rds-icons
- Upstream: https://github.com/glincker/thesvg
- Baseline commit: `4c27869225b9ca66a9dcec925baa53ad6a943402`
- Development branch: `revconn/develop`
- Preserve `main` as the original code reference until a reviewed synchronization or release changes it.
- GitHub fork metadata supplies the upstream link. In local clones, add a remote named `upstream` for `glincker/thesvg`.

## License and asset review

- Code license: MIT for code and packages; other terms for site and artwork.
- Keep LICENSE, THIRD_PARTY_NOTICES.md, LEGAL.md, DISCLAIMER.md, TRADEMARK.md and licenses/. The website source and site graphics use LicenseRef-thesvg-site; a public derivative must meet its visible credit conditions. UI icon art is CC-BY-4.0 with thesvg attribution and change notices. Brand icons have per-icon license metadata and trademark limits; flags have third-party MIT notices. Build any RDS branded site independently or meet the site license credit conditions. Audit icon-by-icon rights before exposing icons through RDS.
- Inventory direct and transitive dependencies from lockfiles and manifests. Record license, provenance and notices for redistributable assets. This review is incomplete until each shipped asset and dependency is checked.

## Rebrand and RDS integration

1. Inventory source names, package names, URLs, environment variables, UI copy, graphics and generated artifacts. Record compatibility and migration impact before edits.
2. Define product identity and RDS interfaces against the actual RDS architecture and API contracts. Keep source attribution visible where required.
3. Implement product changes in small reviews on `revconn/develop`; test affected packages and the public interfaces they expose.
4. Review configuration, credentials, domains and publisher ownership before changing deployment or release settings.

## Release gate

- pages.yml deploys from main; release.yml can publish after a release PR merge or manual dispatch. Review Pages, npm trusted publishers, extension marketplaces and deployment credentials first.
- Do not deploy, publish packages, push release tags or modify production infrastructure before the configuration, license and asset audit is approved.

## Upstream synchronization

1. Fetch upstream and compare its default branch with baseline `4c27869225b9ca66a9dcec925baa53ad6a943402` and the current fork `main`.
2. Review upstream changes for security, licenses, assets, APIs, migrations and workflow changes.
3. Merge or cherry-pick approved changes into a temporary branch from `revconn/develop`; resolve conflicts and run relevant checks.
4. Review and merge into `revconn/develop`. Update this baseline record only after the synchronization is verified.
