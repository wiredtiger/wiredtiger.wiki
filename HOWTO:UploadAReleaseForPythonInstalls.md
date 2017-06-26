# Instructions for uploading a new WiredTiger release version to pypi.

First, you need to be on a system with 2.7 Python, git, build tools and a browser available.

You'll need to get the pypi password for wiredtiger.  You should also register your own username/account on testpypi.  This is useful to do a sanity test to make sure you did the steps right until you're comfortable with the process.  Just know that the account database on testpypi is wiped periodically, so you may have to reregister at some point if you repeat this procedure.

Edit your `~/.pypirc file` with your credentials:

> [distutils]  
> index-servers=  
>     pypi  
>     testpypi  
>  
> [testpypi]  
> repository = https://testpypi.python.org/pypi  
> username = yourname  
> password = XXXXXX  
>
> [pypi]
> repository = https://pypi.python.org/pypi
> username = wiredtiger
> password = XXXXXX

You need a git tree (if you have one, you don't need to clone again):

`$ git clone https://github.com/wiredtiger/wiredtiger.git wt-top`

`$ cd wt-top`

`$ git tag -l`

Find the version you're going to build from the output of `git tag`. In this example, we're using 2.9.2.

`$ export WTVER=2.9.2`

`$ git checkout tags/${WTVER} -b ${WTVER}`

`$ git log | head    # Should have the commit message for the release`

`$ cd build_posix`

`$ sh makemake --clean-and-make`

`$ sh reconf`

The following step might be overkill as we do not need a complete make, but we do need SWIG generated files.

`$ make`

`$ cd ../lang/python`

`$ python setup_pip.py sdist # creates lang/python/dist/wiredtiger-${WTVER}.tar.gz`

`$ tar -xvzf dist/wiredtiger-${WTVER}.tar.gz wiredtiger-${WTVER}/wiredtiger.egg-info/PKG-INFO`

`$ which twine`

If twine is not installed, `pip install twine` should do it.

`$ tar -xvzf dist/wiredtiger-${WTVER}.tar.gz wiredtiger-${WTVER}/wiredtiger.egg-info/PKG-INFO`

Use this form: https://testpypi.python.org/pypi?%3Aaction=submit_form
If this is the first time doing this, you must have a login on testpypi.

Use that page (select Choose File) to upload the PKG-INFO file in
  lang/python/wiredtiger-${WTVER}/wiredtiger.egg-info/PKG-INFO
The click Add Package Info

  $ twine upload dist/wiredtiger-*.tar.gz -r testpypi
  
### Test the Installation
It can be installed within a virtual environment (recommended) via:
   $ virtualenv venv-${WTVER}
   $ . venv-${WTVER}/bin/activate
   (venv-2.9.2) $ pip install -i https://testpypi.python.org/pypi wiredtiger

Quick test (still within the virtual environment):
   $ cat test.py
from wiredtiger import wiredtiger_open, wiredtiger_version
conn = wiredtiger_open("WTPY_TEST", "create")
conn.close()
print(wiredtiger_version())
   $ mkdir WTPY_TEST
   $ python test.py

Clean up:
   $ rm -rf venv-${WTVER}
   $ rm -rf WTPY_TEST

### Upload for real!
Use the form:
   https://pypi.python.org/pypi?%3Aaction=submit_form
If this is the first time doing this, you must have a login on pypi

Use that page to upload the PKG-INFO file in
  lang/python/wiredtiger-${WTVER}/wiredtiger.egg-info/PKG-INFO
 (Choose File) (Add Package Info)

  $ twine upload dist/wiredtiger-*.tar.gz -r pypi
  
Repeat *Test the Installation* above, except don't use testpypi this time:
  $ pip install wiredtiger

