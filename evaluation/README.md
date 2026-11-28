# Description
Scripts utilized to evaluate the patterns detected by the algorithms as
presented in the results section of the report. Utilize `nix-shell` to have
an environment that allows you to run the scripts.

# Layout
- `test/`: unit tests for the 3 set comparison test
- `3_set_comparisson.py`: calculates what percentage of the union of three sets
  of detected patterns is in the intersection
- `jacquard_index.py`: calculates the jacquard index between two set of detected
  patterns
- `descriptive_statistics.py`: calculates the individual statistics described in
  the methodology section of the report
