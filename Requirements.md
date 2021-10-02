Requirements 
===========

natto-py requires the following:

* [MeCab 0.996](http://taku910.github.io/mecab/#download)
* A system dictionary, like [IPA](http://taku910.github.io/mecab/#download), [Juman](http://taku910.github.io/mecab/#download) or [Unidic](http://taku910.github.io/mecab/#download)
* [`cffi 0.8.6`](https://pypi.python.org/pypi/cffi/0.8.6) or greater

The following Python 3 versions are supported:

* [Python 3.5](https://docs.python.org/dev/whatsnew/3.5.html)
* [Python 3.6](https://docs.python.org/dev/whatsnew/3.6.html)
* [Python 3.7](https://docs.python.org/dev/whatsnew/3.7.html)
* [Python 3.8](https://docs.python.org/dev/whatsnew/3.8.html)
* [Python 3.9](https://docs.python.org/dev/whatsnew/3.9.html)

If you are using Python 2, please use [`natto-py` version 0.9.2](https://pypi.org/project/natto-py/0.9.2/).

Installing MeCab from source
=======================

If you have the luxury of compiling from scratch, then I recommend using the option of `--enable-utf8-only` to force MeCab to only use UTF-8:
    
    $ tar zxf mecab-0.996.tar.gz
    $ cd mecab-0.996
    $ ./configure --enable-utf8-only
    $ make && make install

    $ tar zxf mecab-ipadic-2.7.0-20070801.tar.gz
    $ cd mecab-ipadic-2.7.0-20070801
    $ ./configure --with-charset=utf8
    $ make && make install


Installing MeCab via a package manager
=================================

On Mac, you can use the [Homebrew](http://brew.sh/) package manager:

    $ brew install mecab
    $ brew install mecab-ipadic
 
On Ubuntu Linux, you can use [`apt-get`](https://help.ubuntu.com/community/AptGet/Howto):

    $ sudo apt-get install mecab libmecab-dev
    $ sudo apt-get install mecab-ipadic-utf8

On FreeBSD, you can install as a [package or compile from ports](https://www.freebsd.org/doc/handbook/ports.html):

    # install the packages
    $ pkg install japanese/mecab
    $ pkg install japanese/mecab-ipadic

    # or use the ports
    $ cd /usr/ports/japanese/mecab/ && make install clean
    $ cd /usr/ports/japanese/mecab-ipadic/ && make install clean


Installing MeCab on Windows
=======================

On Windows, you only need the [binary package for MS-Windows](http://taku910.github.io/mecab/#download). This includes the `mecab-ipadic` dictionary.

If you are on a 64-bit Windows and you use a 64-bit Python, then you might want to [build a 64-bit version of libmecab.dll](./64-bit-Windows).


----
[Home](../wiki) |
[Next](Installation-and-Configuration)