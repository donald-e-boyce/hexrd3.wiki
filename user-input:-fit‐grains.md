# User Input: fit-grains

Example:
```
fit_grains:
  do_fit: true # if false, extracts grains but doesn't fit. defaults to true

  # estimate: null

  npdiv: 4

  threshold: 0

  tolerance:
    tth: [0.25, 0.20]
    eta: [3.0, 2.0]
    omega: [2.0, 1.0]

  # refit: [1.5, 2]

  sfacmin: 0.05
```
## Keywords
### estimate
Name of a file with an estimate to the solution, presumably a `grains.out` file from a previous run. Only columns 3 through 14 are used, so you could write your own, padding the first three columns with zeros.