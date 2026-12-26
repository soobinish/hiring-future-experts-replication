# Who Trains Future Experts When AI Can Do Junior Work?

Numerical replication archive for the R27 manuscript (24 December 2026), by Soobin Hwang.

**Permanent R27 archive:** [https://doi.org/10.5281/zenodo.25645054](https://doi.org/10.5281/zenodo.25645054).

## Replication files

Download [R27_Replication.zip](R27_Replication.zip), verify the archive against [SHA256SUMS.txt](SHA256SUMS.txt), and extract it to a writable directory. It contains the numerical source code, archived solutions, inputs, aggregate empirical comparison statistics, and detailed reproducibility instructions. No employer microdata are required.

From the extracted archive's root, using Python 3.12:

```sh
python -m pip install -r requirements.txt
python -B run_all.py --exhibits-only
```

This verifies the archived results and rebuilds 39 LaTeX table fragments and 11 PDF graphics. The full numerical replay requires Linux and g++ with C++17 support:

```sh
python -B run_all.py --workers 2
```

See the README within the archive for the faster scoped replay commands, the distinction between numerical replay and parameter searches, and the mapping between archived files and manuscript exhibits. The numerical replay checks local accuracy at archived solutions, not global equilibrium uniqueness. Public aggregate source references are documented in `evidence/SOURCES.md` and `supply25/inputs/README.md` inside the archive.

The version is the final R27 replication package accompanying the revised manuscript dated 24 December 2026.

## License and third-party materials

The original replication software and its associated author-written documentation are licensed under the [MIT License](LICENSE). The archive also contains cited public aggregate statistics and empirical comparison inputs. The MIT License does not extend to third-party materials or rights in their underlying sources; those remain subject to their original terms. See the source documentation within the archive for attribution and links. The research does not represent the official views of the Bank of Korea.

## Citation

If you use the replication materials, please cite Soobin Hwang, *Who Trains Future Experts When AI Can Do Junior Work? Replication Materials*, version R27 (2026), Zenodo. [https://doi.org/10.5281/zenodo.25645054](https://doi.org/10.5281/zenodo.25645054).
