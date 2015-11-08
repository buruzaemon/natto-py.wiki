# Building libmecab.dll on 64-bit Windows

The MeCab [Binary package for MS-Windows](http://taku910.github.io/mecab/#download) works fine when using a 32-bit build of Python for Windows.

But you may encounter problems as soon as you try using a 64-bit Windows Python with this 32-bit MeCab.

## The Problem

When using a 64-bit Python for Windows (`MSC v.1600 64 bit (AMD64)`) with the 32-bit build of mecab on Windows, the `cffi` binding will throw up mysterious and uninformative errors.

    Python 3.4.2 (v3.4.2:ab2c023a9432, Oct  6 2014, 22:16:31) [MSC v.1600 64 bit (AMD64)] on win32
    
    >>> import os
    >>> os.environ['MECAB_PATH']='C:\\Program Files (x86)\\MeCab\\bin\\libmecab.dll'

    >>> from natto import MeCab
    >>> nm = MeCab()
    Traceback (most recent call last):
      File "F:\Python\Python34\lib\site-packages\cffi\api.py", line 400, in _load_backend_lib
        return backend.load_library(name, flags)
    OSError: cannot load library C:\Program Files (x86)\MeCab\bin\libmecab.dll: error 0xc1
 

The solution is to build a **64-bit** libmecab.dll, which we will use instead of the 32-bit libmecab.dll
in your existing MeCab installation.

A Solution
-------------

This is a bit involved, but stick with me.


1. Download the [Visual Studio 2015 Community Edition](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx). During installation, select the Custom installation, and install Visual C++ (under Programming Languages).

1. Download and install [Microsoft Windows SDK for Windows 7 and .NET Framework 4](https://www.microsoft.com/en-us/download/details.aspx?id=8279).

1. If you haven't done so already, download and install the [MeCab Binary package for MS-Windows](http://taku910.github.io/mecab/#download). This will also install the required `mecab-ipadic` system dictionary.

1. Download the MeCab source [mecab-0.996.tar.gz](http://taku910.github.io/mecab/#download). Save to some temporary working folder, for example `C:\temp\MeCab`.

1. Untar `mecab-0.996.tar.gz`, and cd into `mecab-0.996\src`.

1. Patch for `src\feature_index.cpp`:

        # line 356, change cast from size_t to unsigned int
        
        before:  case 't':  os_ << (size_t)path->rnode->char_type;     break;
        after:   case 't':  os_ << (unsigned int)path->rnode->char_type;     break;
                                    ^^^^^^^^^^^^

6. Patch for `src\writer.cpp`:

        # line 260, add cast to unsigned int
        
        before:  case 'L': *os << lattice->size(); break;
        after:   case 'L': *os << (unsigned int)lattice->size(); break;
                                   ^^^^^^^^^^^^

7. Patch for `src\utils.h`:

        # line 27, comment out unnecessary typedef for uint32_t
        
        before:  typedef unsigned long uint32_t;
        after:   /*typedef unsigned long uint32_t;*/

8. Patch for `src\Makefile.msvc.in`:

        # line 6, set machine flag to X64
        
        before:  LDFLAGS = /nologo /OPT:REF /OPT:ICF /LTCG /NXCOMPAT /DYNAMICBASE /MACHINE:X86 ADVAPI32.LIB 
        after:   LDFLAGS = /nologo /OPT:REF /OPT:ICF /LTCG /NXCOMPAT /DYNAMICBASE /MACHINE:X64 ADVAPI32.LIB
                                                                                           ^^^
        
        # line 8, explicitly set DIC_VERSION value
        
        before:  -DDLL_EXPORT -DHAVE_GETENV -DHAVE_WINDOWS_H -DDIC_VERSION=@DIC_VERSION@ \
        after:   -DDLL_EXPORT -DHAVE_GETENV -DHAVE_WINDOWS_H -DDIC_VERSION=102 \ 
                                                                           ^^^
        
        # next, at line 9, explicitly set VERSION value
        
        before:  -DVERSION="\"@VERSION@\"" -DPACKAGE="\"mecab\"" \ 
        after:   -DVERSION="\"0.996\"" -DPACKAGE="\"mecab\"" \
                              ^^^^^

        # finally, at line 11, change the default path to mecabrc
        
        before:  -DMECAB_DEFAULT_RC="\"c:\\Program Files\\mecab\\etc\\mecabrc\""
        after:   -DMECAB_DEFAULT_RC="\"C:\\Program Files (x86)\\mecab\\etc\\mecabrc\""
                                       ^^^^^^^^^^^^^^^^^^^^^^^

9. Visual C++ 2008 is not C99-compliant. [Get the `stdint.h` and `inttypes.h` for Microsoft Visual Studio, revision 26](https://code.google.com/p/msinttypes/downloads/detail?name=msinttypes-r26.zip) (msinttypes-r26.zip)

10. Unzip msinttypes-r26.zip, and save `stdint.h` and `inttypes.h` under the `mecab-0.996` folder. This is one level above the `mecab-0.996\src` folder where the source code lives.

11. Set environment variables for building 64-bit libmecab.dll. Open up a Windows `cmd` window in the `mecab-0.996\src` folder, and execute:

        call "C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\bin\vcvarsx86_amd64.bat"

12. Next, from the `cmd` window open to `mecab-0.996\src`, execute `nmake` and build `libmecab.dll`:

        nmake -f Makefile.msvc.in

13. Copy the resulting `mecab-0.996\src\libmecab.dll` and `.exe` files to your MeCab installation's `bin` dir (back up this folder beforehand, if you need to.  Alternately, you could save the newly-built 64-bit `libmecab.dll` elsewhere,  and use the `MECAB_PATH` environment variable to reference it.


----

References:

*  http://qiita.com/ykchat/items/97dd7be100bfa837b7c4
*  http://blog.yujigraffiti.com/2013/12/mecab-python-0999windows-64bit.html

----
[Previous](Output-Formatting) |
[Home](../wiki)