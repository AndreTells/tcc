# Package Layout

- `call_graph_miner/`: contains the code for generating the call graph given a
  folder containing a list of repositories.
- `clustering_pattern_miner/`: Program that, given a call graph .csv file,
  outputs api usage patterns utilizing the clustering algorithm.
- `dataset_description/`: A short set of scripts used to for statistical tests
  on the call graph .csv file.
- `detected_patterns/`: .txt files containing the patterns found by each of the
  methods tested in the present study.
- `evaluation/`: A short set of scripts to evaluate the patterns found by the
  algorithm based upon the original .csv call graph file
- `filter_mined_data/`: A program that filters down the call graph mined from
  the project down to only those useful for the study
- `itemset_pattern_miner/`: Program that, given a call graph .csv file, outputs
  api usage patterns utilizing the association rule pattern mining algorithm.
- `list_glibc_functions/`:
- `probabilistic_pattern_miner/`: Program that, given a call graph .csv file,
  outputs api usage patterns utilizing the probabilistic api miner algorithm.
- `relatorio/`: The .tex files for the written report 
- `repo_list_generator/`: A program that queries github for repos with C code
  that have over 1500 stars.

# Description

![pipeline](./assets/pipeline_overview.svg)

The present study's development was separated into a series of self contained
modules, each in their own sub-folder. In the interest of replicability, the
nix packaging system was used to lock the versions of the ressources needed to
obtain the results of the study. Thus, the sub-folders each contain the
following file: 

- default.nix : allows one to compile the main product of the module into a
  file, the contents of which depend on the module in question
- shell.nix : creates a shell environment containing all of the needed packages
  for operating and developping the files in the module in question.

To operate the former, utilize the command:
```sh 
  cd <sud-folder>
  nix-build
```

And to operate the latter utilize:
```sh
  cd <sub-folder>
  nix-shell
```

# Run time Dependencies

The project was designed using the nix language along with a pinned version of
nixpkgs to ensure reproducibility of the code. As such, the only dependency that
needs to be installed to interact with the code is the `nix` software itself,
which can be done via their
[website](https://wiki.nixos.org/wiki/Nix_Installation_Guide) depending on your
current OS.

The remaining dependencies are all outlined in the above described `default.nix`
and `shell.nix` files in each of the sub-folders.
