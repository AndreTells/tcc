# Description
A series of python scripts calculating statistics on the dataset used by the
algorithms tested. Utilizing the provided nix shell environment, one can run all
of this easily by specifying the call graph file as below:
```sh 
  nix-shell
  python ./<file> < call graph file >
```

# Layout
- `descriptive_stats.py`: simple stats on amount of distinct elements in columns
  and averages.
- `project_callee_distribution.py`: graph of distribution of #callees per project
- `project_caller_distribution.py`: graph of distribution of #callers per project
- `project_file_distribution.py`: graph of distribution of #files per project
- `project_file_top10.py`: top 10 projects with the most files in the dataset
