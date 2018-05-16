[Return home](https://github.com/charliebury/RIDL/wiki)

The scripts require the following to run:

- *Python 2.7* (main testing performed on 2.7.10)

- The *CCP4 suite* downloaded (version non-specific, but tested on 6.4.0, 6.5, and some minor testing on version 7.0)

- The ```seaborn``` python plotting library (use `pip install seaborn` to gain access to this plotting library).

- A list of calculated doses for the series should be calculated for radiation damage analysis. Visit www.raddo.se for full details on how to download the current version of *RADDOSE-3D*.

- The python module ```numexpr``` appears to not be included on some basic python distributions, and may need installing separately.

In order to check whether the RIDL dependencies are accessible to RIDL, use:

```python runRIDL.py --dependencies```