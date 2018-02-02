This page aims at standardizing our R code!

# Naming conventions
## File Names
### Must
* End in .R
* Be meaningful
* Separate words by _ , not .
### Examples
`prepare_hot_chocolate.R`

## Identifiers
### Must
* Be meaningful and descriptive
* For functions, make function names verbs
### Must NOT
* Don't use _ or -
### Examples
* **Variable:** `calamarsRomana`
* **Function:** `EvaluateResultPasta`
* **Constant:** `SPEEDOFLIGHT`

## Frequent types of function
* Functions that read data from data bases begin with `Retrieve`
* Functions that write data from data bases begin with `Save`
* Functions that read files begin with `Read`
* Functions that write in a file begin with `Write`

# Syntax
## General
### Must
* To indent, use 4 spaces not tabs (that can be changed in the RStudio configuration)
* For assignments, use <- not =
* Line length of maximum 80 characters (that can be changed in the RStudio configuration)
### Must NOT
* Do not use ; at the end of a line

## Spacing
### Must
* Place spaces around all binary operators, such as =, +, -, <-, etc.
* Place a space before the (, except in a function call
* Use space after a comma
### Must NOT
* Do not use spaces around = for assigning function arguments

## Curly Braces
### Must
* Place } on its own line, unless followed by `else`
* Surround else statements with curly braces
### Must NOT
* Do not place { on its own line
### Example
    EvaluateResultPasta <- function(cookOrigin, type=”penne”) {
        if (cookOrigin == “italian”) {
           result <- “excellent”
        } else {
           result <- “poor”
        }
    }

# Organization
## General layout and ordering
If everyone uses the same general ordering, we'll be able to read and understand each other's scripts faster and more easily.

1. File description comment, including purpose of program, inputs, and outputs
2. source() and library() statements
3. Function definitions
4. Executed statements, if applicable (e.g., print, plot)

## Commenting
1. General comments should be identified with # followed by a space
2. Inline comments need 2 spaces before the #
3. Function and object descriptions should adhere to roxygen guidelines
4. Separate function comments from previous code by at least 1 blank line

## Function documentation
Functions should contain a comments section immediately below the function definition line.
### Example
    EvaluateResultPasta <- function(cookOrigin, type=”penne”) {
        # Evaluates the performance of a cook when preparing pasta
        #
        # Args: 
        # cookOrigin: String defining the origin of the cook to be evaluated.
        # type: Type of pasta that is going to be cooked.
        #
        # Returns:
        # The result of the pasta cooked (“excellent” or “poor”).
        if (cookOrigin == “italian”) {
           result <- “excellent”
        } else {
           result <- “poor”
        }
    }

# References
* [http://jef.works/R-style-guide/](http://jef.works/R-style-guide/)
* [https://google.github.io/styleguide/Rguide.xml](https://google.github.io/styleguide/Rguide.xml)
* [https://cran.r-project.org/web/packages/rockchalk/vignettes/Rstyle.pdf ](https://cran.r-project.org/web/packages/rockchalk/vignettes/Rstyle.pdf )