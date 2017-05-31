* Benchmark results should be pushed to a Git repository from CI job
* Add diagram for Generation time
* Diagrams should use common scaling (10^0, 10^2, ...) to make results comparable between runs
* Use Java code to process raw results
* Maybe use some Java based tool for generating diagrams
  * http://www.jfree.org/jfreechart/ seems to be the only option
  * see also: https://stackoverflow.com/questions/265777/what-is-the-best-open-source-java-charting-library-other-than-jfreechart
  * it may be that R (ggplot) or Python ( https://matplotlib.org/ ) is still better choice
* Make industrial query benchmark output benchmark results in MONDO-SAM format (no need to use the benchmark engine itself)

## Benchmark results repository structure

Files are in _italic_, folders in regular case.

  * _ReadMe.md_: Link to config index files and general information on repository
  * m2m
  * m2m-reduced
  * `<config-name>`
    * _config-name.md_: List of results (linking to details) with basic info (date, execution environment, VIATRA repo URL, VIATRA revision)
    * 201704251200-build67
    * 201705051600-build91
    * `<date>-build<build-number>` (or other unique identification)
      * `result files` without diagrams (or maybe only PDF, if vector graphic), including logs, separate JSON files, combined JSON and CSV
    * trend-20170505-dred-performance-optimization
    * `trend-<date>-<id>`
      * Store derived results from trend reports (comparison of different runs)

It would be nice to use Github Pages for browsing the results, but that can wait.
