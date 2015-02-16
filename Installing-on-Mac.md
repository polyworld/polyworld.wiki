# Install Dependencies

## Install Qt
Install the latest Qt binaries and headers (5.4 is the latest as of this writing). A user-friendly installer for the open source version should be available at [http://www.qt.io/download-open-source](http://www.qt.io/download-open-source).

## Install GSL
Install the GNU Scientific Library, which can be found at [http://www.gnu.org/software/gsl](http://www.gnu.org/software/gsl/).

You may try the following sequence of commands in your terminal, which is the procedure I personally used to download, build, and install:
```
cd /tmp && mkdir gsl && cd gsl
curl ftp://ftp.gnu.org/gnu/gsl/gsl-latest.tar.gz > gsl.tgz
tar xf gsl.tgz && cd gsl-*
./configure && make && sudo make install
```