## URL Structure
`https://atcoder.jp/contests/<CONTEST>/tasks/<CONTEST>_<INDEX>`

## upt Script
`upt atcoder <CONTEST> <INDEX>`

## Path
AtCoder parser will save tests to `<ROOT>/<CONTEST>/<INDEX>` by default. (`<ROOT>` was defined in the [readme](https://github.com/ParsaAlizadeh/universal-parser-tool/blob/master/README.md))

If you want to save tests inplace (`./`), add `-i` or `--inplace` argument at the end of the script. 

## Login

First, initialize your login information with this command.

`upt atcoder init`

**NOTE**: After giving info, your login data will be saved in `~/.upt.ini` in a plain text.

To login before parsing a problem, use this template.

`upt atcoder <CONTEST> <INDEX> -l`