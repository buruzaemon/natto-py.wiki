## node-format ##

Sets `STR` as the user-defined node format. Output for morphemes that exist and can be found in the dictionaries used.

* long format: `--node-format=STR` (String)
* short format: `-F STR` (String)
* key-value format: `'node_format': STR`

*Use single-quotes to preserve format options that contain escape chars.*

*When specifying node format, you should also specify formatting for unknown morphemes not found in the dictionary. Please also see [`unk-format`](unk-format).*

*When overriding an existing, default `node-format` value, you must unset that output format type by specifying an empty string. Please also see [`output-format-type`](output-format-type).*

----
[Previous](max-grouping-size) |
[Supported MeCab Options Top](Supported-MeCab-Options) |
[Next](unk-format)