# Description 
Utilize an implementation of the k-modes algorithm
(https://pypi.org/project/kmodes/) applied to a transaction database
style list of entries in a csv file. It expects a file filtered by the
`filter_mined_data/` sub module as input. To build the python script to run the
algorithm utilize `nix-build` and run the command as follows:
```sh
  ./result/bin/clustering graph.txt
```
Since the patterns are output to stdout by default, to save them utilize
instead:
```sh
  ./result/bin/clustering graph.txt >> patterns.txt
```

# Layout
- `default.nix`: build for python script that runs the algorithm in the
  specified data.
- `clustering.py`: python script that runs the algorithm in the
  specified data.
- `python-packages.nix`: nix packaging to pin the specific version of the python
  library supplying the algorithm.

