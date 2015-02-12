# Appendix E: Node Parsing and IPADIC Part-of-Speech ID

When parsing nodes using the IPADIC dictionary, `natto.MeCabNode` will have a `posid` value identifying the node's part-of-speech per the table below. The definitions come from the `pos-id.def` file that comes with `mecab-ipadic`.

POS, Sub-Class 1, Sub-Class 2, and Sub-Class 3 values refer to the part-of-speech classifications that you will see displayed in the MeCab's default output format as `品詞,品詞細分類1,品詞細分類2,品詞細分類3`.

## Part-of-Speech Table

For further details, please refer to this resource on [MeCab 品詞IDの定義](http://mecab.googlecode.com/svn/trunk/mecab/doc/posid.html), and also this page on [IPA POS codes in Japanese and English](http://sourceforge.jp/projects/ipadic/document/postag.txt/ja/1/postag.txt/?printable=1).


----
[Previous](Node-Parsing-char_type) |
[Home](Home) |
[Next](Output-Formatting)