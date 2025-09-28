# Compiling the JPE Replication Report

This page includes useful information to be kept in mind when filling the replication report.

## Computing Environment of the Replicator

This section should include all relevant information about the replicator setup, including, among others:
- OS Information (Windows XX, MacOS XX)
- Hardware Specs (Processor, number of cores, RAM, etc.)
- Software Specs for each of the software/languages used in the replication (e.g., R 4.4.2 with RStudio v.XX)
- Libraries' version, particularly for complex packages 

Details on the version of libraries can be very important to rule out discrepancies due to package updates. Each language has ways of automatically exporting libraries with version details, for instance you can
- use **sessionInfo()** in R
- export environment details in Python, Julia, etc. as with Python's package manager **Anaconda**
```python
conda env export --no-builds > environment.yml
```