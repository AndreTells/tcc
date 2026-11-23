# Description

Given a call graph .csv file, this sub module references the
`glibc_functions_list` to keep only the items that call functions within that
list. Furthermore, after the initial filtering is done, the list is further
filtered to remove any functions that call only one function. To run it, first
compile the script via `nix-build` and then run it as:
```sh
  ./result -i graph.csv -o filtered_graph.csv
```

# Layout
- `eliminate_singles.nix`: build process for python script that eliminates lines
  that happen only once
- `glibc_filter.nix`: nix derivation to build program that filters original
  graph down to only call to glibc functions
- `src/`: source code for program that filters original
  graph down to only call to glibc functions
- `test/`: test cases for the final script
- `main.py`: python script that eliminates lines that happen only once
