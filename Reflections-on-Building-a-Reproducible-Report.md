One of the ancillary goals of this project was to build the entire report as code using Markdown and R, and post it as an online interactive report in Github. With the project nearly complete, this document is intended to capture what worked well about the project, and what the authors might do differently next time.

Areas of focus include:

## Collaborative Aspects ##

* How does Github work as a collaborative authoring environment?
  * Basic formatting can be difficult (e.g., fonts, tables) compared to WYSIWYG tools which can cost time - but this can also be advantageous
  * Merges can be difficult to resolve; mixed line-endings exacerbate this issue
  * Git+Markdown is not a natural environment for many writers

## Mixed Programming Languages ##

* A special set of issues arose because two authors were primarily fluent in R while a third was fluent in Python
* Raw data was loaded and cleaned in python, which returned an R data frame to the the calling function in R
* Some background analysis and prototyping was done in jupyter notebooks, then had to be recreated in R. In some cases,
  results were different and had to be resolved
* Subtle but important differences between python and R can have difficult to detect impacts. For example, the `sd()` function in R computes
  the sample standard deviation (df = n-1) whereas `np.std()` in python returns the population standard deviation (df = n). Once this was
  discovered we standardized on the sample standard deviation even though the population standard deviation is probably more appropriate,
  since it's easier to correct on the python side than on the R side


## Optimizing for Code Readability vs Efficiency ##

* Readability would suggest use of inline code to keep text and code together and provide context. Efficiency would separate
  code from text to make it modular. Which is preferable in projects such as this? Where to draw the line?
* Ideally, descriptive statistics would be generated dynamically with inline code but this can slow the writing process and
  be difficult to troubleshoot. But done well can be more efficient in the long run if the data changes (elimination of ripple
  effects)
  * Suggestion: code descriptive statistics separately and use them to cross-check inline code

## Output: Interactive HTML vs PDF ##

* What are the advantages and tradeoffs of an online research paper with interactive visualizations?
* Is a "static" PDF still necessary? How difficult is it to produce both?

## References ##

* https://emilyriederer.netlify.app/post/rmarkdown-driven-development/