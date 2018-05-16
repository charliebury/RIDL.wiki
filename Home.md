## What is RIDL?
*RIDL* (**R**adiation-**I**nduced **D**ensity **L**oss) is a program to calculate per-atom metrics to describe electron density change between complete diffraction datasets collected at successive doses. It has been primarily developed as a high-throughput tool for site-specific radiation damage analysis, however is also applicable for tracking time-dependent changes in time-resolved crystallographic data.

## Wiki Contents
- [A brief background](https://github.com/charliebury/RIDL/wiki/A-brief-background)
- [Dependencies](https://github.com/charliebury/RIDL/wiki/Dependencies)
- [Writing the RIDL input file](#writing-the-ridl-input-file)
- [Running RIDL from command line](#running-ridl-from-command-line)
- [Inspecting the output](https://github.com/charliebury/RIDL/wiki/Inspecting-the-output)
- [Issues and errors](#issues-and-errors)
- [Citing when using the scripts](https://github.com/charliebury/RIDL/wiki/Citing-when-using-the-scripts)


## Queries and feedback

- Please email csbury@me.com

- Let me know your thoughts so that I can improve the program: https://goo.gl/forms/9aRrEwT1TUUqLroB2 (this is an anonymous form)

- If you see a bug and it is not reported in the "Issues and errors" section below, please let me know!

## How to run in brief

- Compose a plain text input file for the job. See: "*Writing the RIDL input file*" section below

- Check that input data are in a suitable format. See "*What data are needed to run RIDL?*" section below

- Run on command line using ```python runRIDL.py -i input.txt -pco```

- If RIDL does not run to completion, please see the section "*RIDL did not finish, help!*" below for help. 