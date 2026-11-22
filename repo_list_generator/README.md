# Description

The current module queries GitHub for all repos with at least 1500 stars and
that have a significant part of their files written in C. To run this, generate
the executable via :
```sh
  nix-build
```

To obtain the list then, run the command via:
```sh
  ./result/bin/repo_list_generator
```

This will, however, output the list to stdout, to save it into a file utilize: 
```sh 
  ./result/bin/repo_list_generator >> repos.txt
```
