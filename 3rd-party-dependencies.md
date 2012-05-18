## 3rd party code built into WiredTiger binaries

The WiredTiger library binary includes the following 3rd party software, distributed under the following licenses:

| Location | License | Purpose |
|----------|---------|---------|
| `src/include/bitstring.i` | [Modified BSD](http://www.opensource.org/licenses/bsd-license.php) | Bitmap functions in C |
| `src/include/queue.h` | [Modified BSD](http://www.opensource.org/licenses/bsd-license.php) | Basic data tructures in C |
| `src/utilities/util_getopt.h` | [Modified BSD](http://www.opensource.org/licenses/bsd-license.php) | Command line parsing to avoid portability issues with `getopt` |


## 3rd party code included in the repository

In addition, WiredTiger includes a number of 3rd party files in the source repository (and also in release packages).  These files are not included in any WiredTiger binaries.  The details are as follows:

| Location | License | Purpose |
|----------|---------|---------|
| `src/docs/tools/doxypy` | [GPLv2](http://gnu.org/licenses/gpl-2.0.html) | API documentation helper script for the Python API |
| `test/3rdparty/discover-*` | [Modified BSD](http://www.opensource.org/licenses/bsd-license.php) | Python unit test discovery (for Python versions prior to 2.7) |
| `test/3rdparty/testscenarios-*` | [Modified BSD](http://www.opensource.org/licenses/bsd-license.php) | Python unit test support |
| `test/3rdparty/testscenarios-*` | [MIT](http://www.opensource.org/licenses/mit-license.php) | Python unit test extensions |


## Tools used to build release packages

WiredTiger uses a number of 3rd party tools to build release packages that generate files in the release.  These tools are used under the following open source licenses:

| Tool name | License | Purpose | Generated files |
|-----------|---------|---------|-----------------|
| [GNU autoconf](http://www.gnu.org/software/autoconf/) | [GPLv3+](http://gnu.org/licenses/gpl.html), [exception for generated code](http://www.gnu.org/licenses/autoconf-exception.html) | Configuration scripts | `configure`, `aclocal.m4`, `*/Makefile`, `build_posix/config.hin`, `build_posix/gnu-support/*` |
| [GNU automake](http://www.gnu.org/software/autoconf/) | [GPLv2+](http://gnu.org/licenses/gpl-2.0.html) | Generate make files | `*/Makefile.in` |
| [GNU libtool](http://www.gnu.org/software/autoconf/) | [GPLv2+](http://gnu.org/licenses/gpl-2.0.html) | Portable library building script | `build_posix/aclocal/*` |
| [Doxygen](http://doxygen.org/) | [GPL v2](http://www.gnu.org/licenses/old-licenses/gpl-2.0.html) | Generate documentation | `docs/*` |
| [SWIG](http://swig.org/) | [GPL v3](http://swig.org/Release/LICENSE-GPL), generated code [permissive](http://swig.org/Release/LICENSE) | Generate language APIs | `lang/python/{wiredtiger.py,wiredtiger_wrap.c}` |