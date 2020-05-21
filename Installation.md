## Delete old versions
If you used this package before it was a composer project, please remove older versions from your system to avoid bugs.

#### Unix (Linux / macOS)
`sudo rm -rf /usr/local/bin/sugar-pack /usr/local/bin/upgrade_manifest.php`

#### Windows
This package didn't use to work with Windows.

## Installation
The preferred method of installation is through [composer](https://getcomposer.org)

`composer global require sgtpepper9907/sugar-pack`

Make sure to place Composer's system-wide vendor bin directory in your `$PATH` so the executable can be located by your system. This directory exists in different locations based on your operating system; however, some common locations include:

- macOS: `$HOME/.composer/vendor/bin`
- Windows: `%USERPROFILE%\AppData\Roaming\Composer\vendor\bin`
- GNU / Linux Distributions: `$HOME/.config/composer/vendor/bin or $HOME/.composer/vendor/bin`

You could also find the composer's global installation path by running `composer global about` and looking up from the first line.

## Configuration 
Please see the [configuration page](./Configuration).

### Important: 
Windows users **must** configure the default output directory since it is not compatible with UNIX based systems ones, which this tool defaults to.