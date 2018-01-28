## eos-format ##

Sets `STR` as the user-defined end-of-sentence marker format. Virtual node marking the end of the input sentence.

* long format: `--eos-format=STR` (String)
* short format: `-E STR` (String)
* key-value format: `'eos_format': STR`

*Use single-quotes to preserve format options that contain escape chars.*

*When overriding an existing, default `eos-format` value, you must unset that output format type by specifying an empty string. Please also see [`output-format-type`](output-format-type).*

----
[Previous](bos-format) |
[Supported MeCab Options Top](Supported-MeCab-Options) |
[Next](eon-format)