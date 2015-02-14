# Why Even Bother?

MeCab is distributed as a tar-ball of source code that compiles on many different platforms, including Linux, Solaris, Mac OSX, and *BSD. It also is available as a Windows executable. It can be built and run on many different platforms, making it a very convenient and powerful tool when working with Japanese text.

Furthermore, there are bindings available in source-code form for [Perl](http://sourceforge.net/projects/mecab/files/mecab-perl/), [Python](http://sourceforge.net/projects/mecab/files/mecab-python/), [Java](http://sourceforge.net/projects/mecab/files/mecab-java/), and even [Ruby](http://sourceforge.net/projects/mecab/files/mecab-ruby/).

So why even bother creating this package?

1. I really enjoy NLP, but I don't like [wasting time getting SWIG to compile correctly](http://lv4.hateblo.jp/entry/2014/11/10/093912).
2. I wanted to take advantage of Python's good bits, and at the same time hide the complexities of things like string-handling differences between Python 2 and 3.
3. I also wanted an API to MeCab that provided easy access to all the wonderful functionality of that package, while hiding the internal implementation details.
4. I wanted it to work right out of the box, without a compiler, _and even on Windows_.
5. Just wanted to see how easy/fun it would be to produce a Python package. Sadly, it was neither, but  that's a story for another day.

----
[Previous](Usage) |
[Home](Home) |
[Next](API-Documentation)