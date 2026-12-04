# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(diversedata)

#--- Add any other packages below this line ---#
library(moderndive)
library(knitr)
library(here)

boulderData <- read_csv(
  here::here("dat", "boulder-2020-residential_sales.csv")
)
```

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Is there a relationship between the number of bedrooms and
above-ground square footage in the Boulder 2020 residential sales data?

Q2 (Secondary): Does the relationship between the number of bedrooms and
above-ground square footage differ by property location?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
citySummary <- boulderData |>
  group_by(LOCCITY) |>
  summarize(mean_sqft = mean(ABOVE_GROUND_SQFT, na.rm = TRUE))

citySummary
```

    # A tibble: 10 × 2
       LOCCITY        mean_sqft
       <chr>              <dbl>
     1 BOULDER            1557.
     2 ERIE               2640.
     3 LAFAYETTE          1525.
     4 LONGMONT           1758.
     5 LOUISVILLE         1596.
     6 LYONS              1601.
     7 NEDERLAND          1577.
     8 SUPERIOR           2055.
     9 UNINCORPORATED     1950.
    10 WARD                770 

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
ggplot(boulderData, aes(x = ABOVE_GROUND_SQFT)) +
  geom_histogram(binwidth = 250) +
  labs(
    title = "Distribution of Square Footage",
    x = "Above-Ground Square Footage",
    y = "Count"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
boulderData |>
  count(LOCCITY) |>
  mutate(percentage = n / sum(n) * 100) |>
  ggplot(aes(x = LOCCITY, y = percentage)) +
  geom_col() +
  coord_flip() +
  labs(
    title = "Percentage of Residential Sales by City",
    x = "City",
    y = "Percentage (%)"
  )
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:**

Task: G3

``` r
ggplot(boulderData, aes(x = BEDROOMS, y = ABOVE_GROUND_SQFT)) +
  geom_point() +
  geom_smooth(method = "lm") +
  labs(
    title = "Bedrooms vs. Square Footage",
    x = "Number of Bedrooms",
    y = "Above-Ground Square Footage"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: The graph shows that homes with more bedrooms tend to have
more above-ground square footage. The points are spread out, so homes
with the same number of bedrooms can still have different sizes.

**Secondary Question:**

Task: G6

``` r
ggplot(boulderData, aes(x = BEDROOMS, y = ABOVE_GROUND_SQFT)) +
  geom_point() +
  geom_smooth(method = "lm", se = FALSE) +
  facet_wrap(~ LOCCITY) +
  labs(
    title = "Bedrooms vs. Square Footage by City",
    x = "Number of Bedrooms",
    y = "Above-Ground Square Footage"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion: Most locations show a positive relationship between bedrooms
and above-ground square footage, but the slopes differ between
locations. Some locations have very few records. For example, Ward has
only two records, so its line should be interpreted carefully.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
bedroomModel <- lm(ABOVE_GROUND_SQFT ~ BEDROOMS, data = boulderData)

summary(bedroomModel)
```

    Call:
    lm(formula = ABOVE_GROUND_SQFT ~ BEDROOMS, data = boulderData)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -2900.5  -408.4   -96.4   300.6  5514.5 

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept)   312.11      36.01   8.668   <2e-16 ***
    BEDROOMS      458.09      10.53  43.522   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 668.9 on 3050 degrees of freedom
    Multiple R-squared:  0.3831,    Adjusted R-squared:  0.3829 
    F-statistic:  1894 on 1 and 3050 DF,  p-value: < 2.2e-16

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
get_regression_table(bedroomModel)
```

    # A tibble: 2 × 7
      term      estimate std_error statistic p_value lower_ci upper_ci
      <chr>        <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept     312.      36.0      8.67       0     242.     383.
    2 BEDROOMS      458.      10.5     43.5        0     437.     479.

Discussion: I chose to examine the regression coefficient for bedrooms.
It appears in the BEDROOMS row of the estimate column. The estimate is
about 458, meaning that one additional bedroom is associated with about
458 more square feet of above-ground space, on average.
<!----------------------------------------------------------------------------->

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
write_csv(citySummary, here::here("output", "city_summary.csv"))
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(bedroomModel, here::here("output", "bedroom_model.rds"))

loadedModel <- readRDS(here::here("output", "bedroom_model.rds"))

loadedModel
```

    Call:
    lm(formula = ABOVE_GROUND_SQFT ~ BEDROOMS, data = boulderData)

    Coefficients:
    (Intercept)     BEDROOMS  
          312.1        458.1  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
