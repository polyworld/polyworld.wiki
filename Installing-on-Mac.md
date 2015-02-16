# Install Dependencies

## Install XCode command-line tools
If you already have XCode command-line tools installed, then typing `clang++` at the terminal should produce output like the following:
```
clang: error: no input files
```
If they aren't installed, then the `clang++` command should automagically initiate the installation for you.

## Install Qt
Install the latest Qt binaries and headers (5.4 is the latest as of this writing). A user-friendly installer for the open source version should be available at [http://www.qt.io/download-open-source](http://www.qt.io/download-open-source).

In a perfect world, `qmake` will now be on your PATH, which you can verify on the terminal. In my case, after I used the installer it was necessary for me to add the following to my `~/.bash_profile`:
```
export PATH=$PATH:~/Qt/5.4/clang_64/bin
```
At the very least, you'll need to replace `~/Qt` with the directory you installed to, and `5.4` with the version you installed.

## Install GSL
Install the GNU Scientific Library, which can be found at [http://www.gnu.org/software/gsl](http://www.gnu.org/software/gsl/).

You may try the following sequence of commands in your terminal, which is the procedure I personally used to download, build, and install:
```
cd /tmp && mkdir gsl && cd gsl
curl ftp://ftp.gnu.org/gnu/gsl/gsl-latest.tar.gz > gsl.tgz
tar xf gsl.tgz && cd gsl-*
./configure && make && sudo make install
```