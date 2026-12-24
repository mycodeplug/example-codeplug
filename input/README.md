This directory contains subdirectories that will be built into
codeplug import files by `tox`.

Each subdirectory should contain a `generate.py` script, which `tox` runs to
create the codeplug. `tox -e shell` runs executable `generate.sh` scripts instead.

The output top-level dir may be specified by the `OUTPUT` environment
variable.
