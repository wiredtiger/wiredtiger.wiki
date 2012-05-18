WiredTiger uses a number of 3rd party tools to build release packages.  These tools are used under the following open source licenses:

| Tool name | License | Purpose | Generated files |
|-----------|---------|---------|-----------------|
| [GNU autoconf](http://www.gnu.org/software/autoconf/) | [GPLv3+](http://gnu.org/licenses/gpl.html), [exception for generated code](http://www.gnu.org/licenses/autoconf-exception.html) | Configuration scripts | `configure`, `*/Makefile` |
| [GNU automake](http://www.gnu.org/software/autoconf/) | [GPLv2+](http://gnu.org/licenses/gpl-2.0.html) | Generate make files | `*/Makefile.in` |
| [GNU libtool](http://www.gnu.org/software/autoconf/) | [GPLv2+](http://gnu.org/licenses/gpl-2.0.html) | Portable library building script | `build_posix/gnu-support/*` |
| [Doxygen](http://doxygen.org/) | [GPL v2](http://www.gnu.org/licenses/old-licenses/gpl-2.0.html) | Generate documentation | `docs/*` |
| [SWIG](http://swig.org/) | [GPL v3](http://swig.org/Release/LICENSE-GPL), generated code [permissive](http://swig.org/Release/LICENSE) | Generate language APIs | `lang/python/{wiredtiger.py,wiredtiger_wrap.c}` |
