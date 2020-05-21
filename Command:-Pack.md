## Description
Creates a ZIP file with the package contents.

## Arguments
- **package**: The folder containing the package to be packed.

## Options
- **--dir | -d** : Specify the directory where the ZIP file will be created.
- **--output | -o**: Specify the name of the created ZIP file.
- **--skip-upgrade | -s**:  Skips the manifest upgrade.
- **--upgrade-type | -u**: Type of upgrade to apply to manifest according to [semantic versioning](https://semver.org/): PATCH|MINOR|MAJOR [default: "PATCH"]