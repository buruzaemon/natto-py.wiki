## output-format-type ##

Sets output format type (chasen, chasen2, wakati, yomi, none, ...).

* long format: `--output-format-type=TYPE` (String)
* short format: `-O TYPE` (String)
* key-value format: `'output_format_type': TYPE`

When overriding an existing, named format using [`node-format`](node-format), [`unk-format`](unk-format), [`bos-format`](bos-format) and/or [`eos-format`](eos-format), you must must first unset the named format by specifying an empty string with `output-format-type`.


Assume the following "foo" format is defined the `mecabrc` file:

    ; foo format
    node-format-foo = %m\n 
    unk-format-foo = ?\n
    bos-format-foo = %S\n
    eos-format-foo = EOS\n


If you wish to override the [`node-format-foo`](node-format-foo) and [`unk-format-foo`](unk-format-foo), you must also unset the "foo" format using `output-format-type`. Here is an example using key-value format:

    nm = MeCab({'node_format': r'%m,%f[8]\n', 
                'unk_format': r'?,?\n', 
                'output_format_type':''})


----
[Previous](lattice-level) |
[Supported MeCab Options Top](Supported-MeCab-Options) |
[Next](all-morphs)