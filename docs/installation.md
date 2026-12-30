# Installation and runtime prerequisites

## Required system tools

The README requires GDAL 3.6 or newer with command-line utilities, Python 3.11+ with matching GDAL Python bindings and NumPy for the Python example, and Bash. The copyable Ubuntu apt path below targets Ubuntu 24.04 or newer; older Ubuntu releases may ship a system Python below the stated minimum.

On Ubuntu, the README's system-package path is:

```bash
sudo apt-get update
sudo apt-get install gdal-bin python3-gdal python3-numpy
gdalinfo --version
ogrinfo --version
python3 --version
python3 -c "from osgeo import gdal; import numpy; print(gdal.VersionInfo('--version'), numpy.__version__)"
```

These packages install the distribution's matched GDAL executable, Python bindings, and NumPy for the system interpreter. Run the Python example with that same `python3`; a conventional isolated virtual environment will not see apt-managed `osgeo`/NumPy packages unless explicitly created with system site packages. Do not mix the system `python3-gdal` package with an unrelated pip GDAL wheel or a different GDAL shared library; the Python bindings must match the native GDAL ABI and interpreter.

Other OSes should use the official [GDAL installation guidance](https://gdal.org/en/stable/download.html) or a trusted OS package manager and record GDAL version, architecture, enabled drivers, and Python binding compatibility. Do not infer that the Ubuntu apt commands apply to Windows/macOS.

## Run examples

From a clean checkout:

```bash
bash examples/01-ogr2ogr-conversion/run.sh
```

Shell examples generate synthetic data under each example's `output/` directory. The Python integration additionally requires compatible NumPy and GDAL Python bindings:

```bash
python3 -c "from osgeo import gdal; import numpy; print(gdal.VersionInfo('--version'), numpy.__version__)"
python3 examples/06-python-integration/run.py
```

Keep generated files in disposable output directories. The repository's current pyproject does not declare the full native runtime; install and verify system GDAL separately.

**Status: Ubuntu system install and native/Python ABI boundary documented; no independent install or cross-platform validation performed.**
