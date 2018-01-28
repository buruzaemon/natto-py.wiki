## output-format-type ##

Sets output format type (chasen, chasen2, wakati, yomi, none, ...).

* long format: `--output-format-type=TYPE` (String)
* short format: `-O TYPE` (String)
* key-value format: `'output_format_type': TYPE`

When overriding an existing, default format using [`node-format`](node-format), [`unk-format`](unk-format), [`bos-format`](bos-format) and/or [`eos-format`](eos-format), you must must first unset the named format by specifying an empty string with `output-format-type`.

Assume the following default format is defined in the `mecabrc` file:

    ; default format
    node-format = %m\n 
    unk-format = ?\n
    bos-format = %S\n
    eos-format = EOS\n


For example, if you wish to override the [`node-format`](node-format) and [`unk-format`](unk-format), in this case you must also unset the default format using `output-format-type`. Here is an example using key-value format:

    nm = MeCab({'node_format': r'%m,%f[8]\n', 
                'unk_format': r'?,?\n', 
                'output_format_type':''})


----
[Previous](lattice-level) |
[Supported MeCab Options Top](Supported-MeCab-Options) |
[Next](all-morphs)