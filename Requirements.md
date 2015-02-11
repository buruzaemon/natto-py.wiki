Requirements 
===========

natto-py requires the following:

* [MeCab 0.996](http://code.google.com/p/mecab/downloads/list)
* A system dictionary, like [mecab-ipadic](https://code.google.com/p/mecab/downloads/detail?name=mecab-ipadic-2.7.0-20070801.tar.gz&can=2&q=) or [mecab-jumandic](https://code.google.com/p/mecab/downloads/detail?name=mecab-jumandic-5.1-20070304.tar.gz&can=2&q=)
* [`cffi 0.8.6`](https://pypi.python.org/pypi/cffi/0.8.6) or greater

The following Python versions are supported:

* [Python 2.7.8](https://www.python.org/download/releases/2.7.8/)
* [Python 3.2.5](https://www.python.org/download/releases/3.2.5/)
* [Python 3.3.5](https://www.python.org/download/releases/3.3.5/)
* [Python 3.4.2](https://www.python.org/downloads/release/python-342/)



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

On Windows, you only need the [mecab-win installer](https://code.google.com/p/mecab/downloads/detail?name=mecab-0.996.exe). This includes the `mecab-ipadic` dictionary.

If you are on a 64-bit Windows and you use a 64-bit Python, then you might want to [build a 64-bit version of libmecab.dll](./64-bit-Windows).

Installing cffi
==========

Install [`cffi`](https://cffi.readthedocs.org/en/) as you would with any Python package:

    $ pip install cffi




----
[Home](../wiki) |
[Next](Installation-and-Configuration)