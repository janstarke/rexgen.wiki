# What is `rexgen`?
`rexgen` is a library which allows you to create all words that match the given regular expression.

*The aim of this tool is to check if some secret follows a given pattern, which is an integral part of penetration tests. This tool is _not_ intended to be used for real attacks against any secrets.*

For example, if you feed `rexgen` with the value `index.php?id=[1-5]` it creates the following results:
```
index.php?id=1
index.php?id=2
index.php?id=3
index.php?id=4
index.php?id=5
```

# How can I use `rexgen`?

Currently, `rexgen` is usable via two interfaces:

## C++ API
```C++
char_type word[BUFSIZE];
Regex* re = parse_regex("index.php?id=[1-5]");
Iterator* iter = re->iterator();
while (iter->hasNext()) {
  iter->next(word, BUFSIZE-1);
  /* do something with 'word' */
}
```

## Lua API
```lua
local rexgen = require 'rexgen'

if (#arg ~= 1 and #arg ~= 2) then
  print 'Usage: rexgen.lua [-i] <regex>'
  return
end

if (arg[1] == "-i" and #arg < 2) then
  print 'Usage: rexgen.lua [-i] <regex>'
  return
end


local regex;
local ignoreCase = false;
if (arg[1] == "-i") then
  ignoreCase = true
  regex = arg[2]
else
  ignoreCase = fale
  regex = arg[1]
end


local words, tree = rexgen.parse_regex(regex, ignoreCase)

--[[
print(tree)
--]]

for word in words do
  print(word)
end
```

# Which parameters are supported?

The Lua-Script above currently supports the following parameters

| Parameter | Meaning | Behaviour |
|-----------|---------|-----------|
| -i | ignore case | create all variants of uppercase and lowercase, e.g. the regex `moo` would create the values `moo`, `Moo`, `mOo`, `MOo`, `moO`, `MoO`, `mOO` and `MOO` |

As you can see, the documented parameters are supported by the library itself. The Lua scripts simply forwards the parameters to librexgen.

The native frontend supports the following parameters

| Parameter | Meaning | Behaviour |
|-----------|---------|-----------|
| `-t` | print syntax tree |
| `-i` | ignore case |create all variants of uppercase and lowercase, e.g. the regex `moo` would create the values `moo`, `Moo`, `mOo`, `MOo`, `moO`, `MoO`, `mOO` and `MOO` |
| `-r` | randomize | randomize order of values (will be slower) |
| `-f` _`<file>`_ | read from file; use `-` to read from stdin | use can use `0` in the regular expression to refer to the read word. If you use `\0`, then this parameter is mandatory |
| `-u8` | UTF-8 || the generated output is encoded in UTF-8 |
| `-u16`_`[le]`_ | UTF-16 (LE) | the generated output is encoded in UTF-16BE resp. UTF-16LE |
| `-u32`_`[le]`_ | UTF-32 (LE) | the generated output is encoded in UTF-32BE resp. UTF-32LE |
| `-b` | byte order mark | output will be prepended with a single byte order mark character |
| `-w` | display warranty information | |
| `-c` | display redistribution conditions | |

# Does `rexgen` support UNICODE?

Partly. rexgen can only parse UTF-8 based regular expressions. Any other characters are ignored by the parser.

Output will always be in one of UTF-8, UTF-16 or UTF-32. You can specify what your preference is; UTF-8 is the default. 

# Which kinds of regular expressions are allowed?
| Syntax | Name | Description |
|--------|------|-------------|
| `abc123` | terminals (compound) | generates a string, containing of the given characters in the given order |
| `\n` | line feed | |
| `\r` | carriage return | |
| `\t` | tabulator | |
| `\`_`c`_ | terminal | the character _`c`_ (must be no digit or any of `n`, `r`, `t`) |
| `[123a-f]` | character class | generates every character in the class exactly once |
| `(`_`re1`_<code>&#124;</code>_`re2`_`)` | alternative | creates all values which match `_re1_`, then creates all values which match `_re2_` |
| _`re1 re2`_ | compound| creates all values which match `_re1_` and combines them with all values which match `_re2_`, one by one |
| _`re`_`{`_`m`_`,` _`n`_`}` | quantifier | creates all values which match `_re_`, and combines them together at least `_m_` times and at most `_n_` times ||
| `\0` | pipe reference | will be replaced with the respective line of input. input can be either a file (specified with `-f wordlist.txt` or  pipe (specified with `-f -`). Using this, one can do something like this: `rexgen -f htmltags.txt '<(\0) id="[0-9]">xyz</\1>'`. The pipe reference `\0` can appear multiple times in a regular expression, you do not need to create a capturing group: `rexgen -f htmltags.txt '<\0 id="[0-9]">xyz</\0>'` does also work. |
| `\`_`n`_ | back reference | will be replaced by the value created with the _n_ th (with 1<=_n_<=9) opened alternative/group; e.g. <code><(script&#124;link&#124;embed&#124;object)>xyz</\1></code> creates the results `<script>xyz</script>`, `<link>xyz</link>`, `<embed>xyz</embed>` and `<object>xyz</object>` |