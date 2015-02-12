# Usage

## Before You Begin Parsing

Before you start using natto-py, I highly suggest trying out `mecab` from the command-line. Spend some time acquainting yourself with the many [high-level options](http://mecab.googlecode.com/svn/trunk/mecab/doc/index.html#usage-tools2) that come with MeCab. If you find that the stock output formats do not do what you want, then come up with your own. Also, please pay close attention to the encodings of both MeCab and the dictionaries used. 

## Python Version and String-handling

### Python 2

* Please use the same character encoding as the ``charset`` value as MeCab's system dictionary for all input. 
* All MeCab output via ``natto-py`` will likewise be in the same encoding as the system dictionary's ``charset``.

### Python 3

* natto-py will examine the `charset` of MeCab's system dictionary, and automatically translate all input from Unicode into this character encoding.
* Similary, all MeCab output via natto-py will be translated from the system dictionary `charset` into Unicode.

## Usage Examples

Here are some simple examples for using natto-py:

#.  [とりあえず使ってみよう！](../wiki/とりあえず使ってみよう！): Start using natto-py to check your MeCab and dictionary info, parse a sentence using default `chasen` format
#. [わかち書き Parsing](../wiki/わかち書きParsing): Tokenize a sentence into its parts of speech
#. [N-Best 読み](../wiki/N-Best-読み): Obtain the 2 best probable readings for a list of kanji
#. [振り仮名変換](../wiki/振り仮名変換): Converting kanji in text to furigana
#. [出力フォーマットの指定](../wiki/出力フォーマットの指定): User-defined Output Formatting


----
[Previous](Installation-and-Configuration) |
[Home](../wiki) |
[Next](Why-Even-Bother)