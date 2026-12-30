# Installation and runtime prerequisites

## Required system tools

The README requires GDAL 3.6 or newer with command-line utilities, Python 3.11+ with GDAL Python bindings for the Python example, and Bash.

On Ubuntu, the README's system-package path is:

```bash
sudo apt-get update
sudo apt-get install gdal-bin python3-gdal
gdalinfo --version
ogrinfo --version
```

These packages install the distribution's matched GDAL executable and Python bindings. Do not mix the system `python3-gdal` package with an unrelated pip GDAL wheel or a different GDAL shared library; the Python bindings must match the native GDAL ABI and interpreter. Confirm the actual Python environment before running the Python example.

Other OSes should use the official [GDAL installation guidance](https://gdal.org/en/stable/download.html) or a trusted OS package manager and record GDAL version, architecture, enabled drivers, and Python binding compatibility. Do not infer that the Ubuntu apt commands apply to Windows/macOS.

## Run examples

From a clean checkout:

```bash
bash examples/01-ogr2ogr-conversion/run.sh
```

Shell examples generate synthetic data under each example's `output/` directory. The Python integration additionally requires compatible NumPy and GDAL Python bindings:

```bash
python -c "from osgeo import gdal; import numpy; print(gdal.VersionInfo('--version'), numpy.__version__)"
python examples/06-python-integration/run.py
```

Keep generated files in disposable output directories. The repository's current pyproject does not declare the full native runtime; install and verify system GDAL separately.

**Status: Ubuntu system install and native/Python ABI boundary documented; no independent install or cross-platform validation performed.**
