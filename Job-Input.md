Job Input
================
This is the top level input section, giving information about how and where the job will be run.
The parameters tell the folder where the job is run, the number of processes.


Keywords
------------

* ``analysis_name`` - name to use as a prefix for creating various output files;
   defaults to **analysis**; note that the value can contain as slash, indicating an
   output directory path, but the directories need to exist--they are not created
* ``working_dir``: the directory where to look for data files; defaults to the current directory
* ``multiprocessing``: tells how many processes to use, if available; values can 
    be: 
  * **all**: use all available processes
  * **half**: use half the available processes and at least one
  * a positive integer: use that number, if possible
  * a negative integer: use all but that number

Example
----------

Example ::
```
analysis_name: ruby/scan-0
working_dir: 

# "all", "half", or -1 means all but one, defaults to -1
multiprocessing: -1
  <section>:
   <key>:<value>
```