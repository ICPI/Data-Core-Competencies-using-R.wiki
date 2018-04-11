1. **principles of [tidy data](https://vita.had.co.nz/papers/tidy-data.pdf)**
   - standard/consistent way to organize data in datasets
   - facilitate data exploration
   - principles
     1. Each variable must have its own column. 
     2. Each observation must have its own row.
     3. Each value must have its own cell.
   - what are mess datasets?
2. **reproducibility/transparency**
   - why do we write code?
   - code should be "self evident" but you should comment on "the why" and to break into smaller units/chunks of code
   - reproducibility: why?
     - Can you really trust the results?
     - Are the results accurate?
     - What assumptions were made along the way?
     - Can you audit the report/study?
     - Was it done efficiently?
    - Add README.md file
    - Share code/results in dynamic web-based documents, eg Github
3. **workflow basics**
   - Use of R projects in R studio
   - Use of `here`
   - Human readable file structure
     - Do not dump your scripts into a folder
   - Integration with github
   - Don't use absolute paths (avoid use of `setwd()` and `rm(lists=ls())`)
   - never modify raw data
   - consistent, intuitive, and logical folder (not to mention variable naming (lower/snake case/ camel case ))
   - break out long code into multiple scripts
   - separate out code, data, and other documents
   - Add README.md documents to explain purpose/work/context/nuances/other info AND keep it up to date!
4. **data visualizing (basics)**
   - benefits of visualizing (e.g. Anscombe's quartet)
   - value of seeing data while working with it, understand distributions and outliers
   - `ggplot()` syntax/template
   - different types of plots
   - aesthetics
   - faceting/small multiples
5. **data transformation** 
   - working with "verbs"
   - from R4DS:
     - Pick observations by their values (`filter()`).
     - Reorder the rows (`arrange()`).
     - Pick variables by their names (`select()`).
     - Create new variables with functions of existing variables (`mutate()`).
     - Collapse many values down to a single summary (`summarise()`).
6. **conditions - if/ifelse statements**
   - logical operators
   - using `ifelse()` vs `case_when()`
   - `if` statements (where condition y is met do x)
7. **summarizing data**
    - melt v cast
    - `group()`
    - `summarise()` & `summarise_at()`
8. **reshaping data**
9. **merging datasets**
10. **iterating**
11. **working with string data**
12. **importing/exporting/data formats**