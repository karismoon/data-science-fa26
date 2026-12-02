Massachusetts Highway Stops
================
Karis Moon
2026-11-23

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## Warning: package 'tidyverse' was built under R version 4.5.3

    ## Warning: package 'ggplot2' was built under R version 4.5.3

    ## Warning: package 'tibble' was built under R version 4.5.3

    ## Warning: package 'tidyr' was built under R version 4.5.3

    ## Warning: package 'readr' was built under R version 4.5.3

    ## Warning: package 'purrr' was built under R version 4.5.3

    ## Warning: package 'dplyr' was built under R version 4.5.3

    ## Warning: package 'stringr' was built under R version 4.5.3

    ## Warning: package 'forcats' was built under R version 4.5.3

    ## Warning: package 'lubridate' was built under R version 4.5.3

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

    ## Warning: package 'broom' was built under R version 4.5.3

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- './data/ma_statewide_2020_04_01.rds'
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
df_data %>% 
  glimpse()
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

**Observations**:

- What are the basic facts about this dataset?
- There are 24 columns and 3,416,238 different rows
- There appears to be one row per stop, with details about the arrest
  like date, location, type, county, subject details, outcome, and more
  details about the nature of the arrest recorded.
- There are a lot of NAs in columns about contraband, frisk_performed,
  search_basis

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
df_data %>% 
  ggplot(aes(subject_race)) +
  geom_bar()
```

![](c12-policing-assignment_files/figure-gfm/q3-task-1.png)<!-- -->

``` r
df_data %>% 
  ggplot(aes(raw_Race)) +
  geom_bar() +
  theme(axis.text.x = element_text(angle = 270, vjust = 0.5, hjust = 0))
```

![](c12-policing-assignment_files/figure-gfm/q3-task-2.png)<!-- -->

**Observations**:

- What are the unique values for `subject_race`? asian/pacific islander,
  black, hispanic, white, other, unknown, NA
- What are the unique values for `raw_Race`? A, American Indian or
  Alaskan Native, Asian or Pacific Islander, Black, Hispanic, Middle
  Eastern or East Indian (South Asian), None - for no operator present
  citations only, White, NA
- What is the overlap between the two sets? Asian or Pacific Islander,
  Black, Hispanic, White, NA
- What is the difference between the two sets? subject_race has other
  and unknown raw_Race has A, American Indian or Alaskan Native, Middle
  Eastern or East Indian (South Asian), None

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.
df_data %>% 
  mutate(
    raw_Race = tolower(raw_Race),
    raw_Race = replace_when(raw_Race, raw_Race == "asian or pacific islander" ~ "asian/pacific islander"),
    race_match = (raw_Race == subject_race)
  ) %>% 
  # pull(raw_Race) %>% 
  # unique()
  summarize(mean(race_match, na.rm = TRUE))
```

    ## # A tibble: 1 × 1
    ##   `mean(race_match, na.rm = TRUE)`
    ##                              <dbl>
    ## 1                            0.973

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- Since it matches 97.29% of the time, it’s probably an unprocessed
  version of subject_race.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
df_data %>% 
  group_by(subject_age) %>% 
  summarize(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  ggplot(aes(subject_age, arrest_rate)) +
  geom_col()
```

    ## Warning: Removed 1 row containing missing values or values outside the scale range
    ## (`geom_col()`).

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
df_data %>% 
  group_by(subject_sex) %>% 
  summarize(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  ggplot(aes(subject_sex, arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-2.png)<!-- -->

``` r
df_data %>% 
  group_by(subject_race) %>% 
  summarize(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  mutate(subject_race = fct_reorder(subject_race, arrest_rate)) %>% 
  ggplot(aes(subject_race, arrest_rate)) +
  geom_col()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-3.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - The highest peak is around teenagers, with 15 year olds having the
    highest rate of arrests.
  - Besides that, arrest rates go slowly and steadily up until around
    age 30, where it decreases again.
- How does `arrest_rate` tend to vary with `subject_sex`?
  - Males have a little more than twice the arrest rate of females.
- How does `arrest_rate` tend to vary with `subject_race`?
  - Races in order of lowest to highest arrest rate are: asian, white,
    other, black, hispanic.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - white, black, and hispanic.
- Which `subject_race` levels have terms in the model?
  - hispanic and white.

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race

fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>% 
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - hispanic has the highest probability, white has the lowest
    probability
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - There might be a bigger Hispanic than Black population in MA.
  - Counties/areas with bigger Hispanic populations might have more
    police.
  - MA police might be highly discriminatory against Hispanic people.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - The county of arrest might be related to the second potential
    explanation if we join it with the racial breakdown of each county.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>% 
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - The intercept case becomes more likely, while the subject being
    Black has negative effects on the likelihood of getting arrested and
    the subject being Hispanic has lower effects.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - It tells us that the police officer searched the person who was
    stopped. In cases where a frisk was not performed or the data says
    NA for whatever reason, it does not tell us that the person was not
    carrying illegal goods.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

Are certain counties more likely to have arrests made?

``` r
# Check if there are a good number of records for each county

df_data %>% 
  group_by(county_name) %>% 
  summarize(count = n()) %>% 
  arrange(desc(count))
```

    ## # A tibble: 15 × 2
    ##    county_name        count
    ##    <chr>              <int>
    ##  1 Worcester County  661043
    ##  2 Suffolk County    548017
    ##  3 Middlesex County  523257
    ##  4 Hampden County    371722
    ##  5 Norfolk County    271020
    ##  6 Essex County      259037
    ##  7 Bristol County    188396
    ##  8 Plymouth County   166702
    ##  9 Berkshire County  127399
    ## 10 Franklin County    99730
    ## 11 Barnstable County  97767
    ## 12 Hampshire County   85024
    ## 13 <NA>                6666
    ## 14 Nantucket County    5781
    ## 15 Dukes County        4677

``` r
fit_q9a <-
  glm(
    formula = arrest_made ~ county_name,
    data = df_data %>% 
      mutate(county_name = fct_relevel(county_name, "Worcester County")),
    family = "binomial"
  )

fit_q9a %>% tidy()
```

    ## # A tibble: 14 × 5
    ##    term                         estimate std.error statistic  p.value
    ##    <chr>                           <dbl>     <dbl>     <dbl>    <dbl>
    ##  1 (Intercept)                  -3.64      0.00780  -467.    0       
    ##  2 county_nameBarnstable County -0.0969    0.0226     -4.28  1.86e- 5
    ##  3 county_nameBerkshire County  -0.478     0.0237    -20.2   1.51e-90
    ##  4 county_nameBristol County     0.699     0.0131     53.2   0       
    ##  5 county_nameDukes County      -0.00985   0.0936     -0.105 9.16e- 1
    ##  6 county_nameEssex County       0.557     0.0124     45.0   0       
    ##  7 county_nameFranklin County   -0.554     0.0274    -20.3   2.63e-91
    ##  8 county_nameHampden County     0.172     0.0124     13.9   8.40e-44
    ##  9 county_nameHampshire County  -0.504     0.0288    -17.5   1.15e-68
    ## 10 county_nameMiddlesex County   0.0227    0.0117      1.94  5.19e- 2
    ## 11 county_nameNantucket County   0.636     0.0626     10.2   3.07e-24
    ## 12 county_nameNorfolk County    -0.135     0.0152     -8.91  5.06e-19
    ## 13 county_namePlymouth County    0.143     0.0165      8.68  4.06e-18
    ## 14 county_nameSuffolk County    -0.260     0.0125    -20.8   1.80e-96

Does race affect the likelihood of receiving a warning vs. citation
vs. arrest?

``` r
# Make sure outcomes are mutually exclusive
df_data %>% 
  filter(
    (arrest_made == TRUE & citation_issued == TRUE) |
    (arrest_made == TRUE & warning_issued == TRUE) |
    (citation_issued == TRUE & warning_issued == TRUE)
  )
```

    ## # A tibble: 0 × 24
    ## # ℹ 24 variables: raw_row_number <chr>, date <date>, location <chr>,
    ## #   county_name <chr>, subject_age <int>, subject_race <fct>,
    ## #   subject_sex <fct>, type <fct>, arrest_made <lgl>, citation_issued <lgl>,
    ## #   warning_issued <lgl>, outcome <fct>, contraband_found <lgl>,
    ## #   contraband_drugs <lgl>, contraband_weapons <lgl>, contraband_alcohol <lgl>,
    ## #   contraband_other <lgl>, frisk_performed <lgl>, search_conducted <lgl>,
    ## #   search_basis <fct>, reason_for_stop <chr>, vehicle_type <chr>, …

``` r
# Make a new column showing output
df_data %>% 
  mutate(outcome = case_when(
    arrest_made == TRUE ~ 3,
    citation_issued == TRUE ~ 2,
    warning_issued == TRUE ~ 1,
    .default = 0
  )) %>% 
  select(arrest_made, citation_issued, warning_issued, outcome, everything())
```

    ## # A tibble: 3,416,238 × 24
    ##    arrest_made citation_issued warning_issued outcome raw_row_number date      
    ##    <lgl>       <lgl>           <lgl>            <dbl> <chr>          <date>    
    ##  1 FALSE       TRUE            FALSE                2 1              2007-06-06
    ##  2 FALSE       FALSE           TRUE                 1 2              2007-06-07
    ##  3 FALSE       FALSE           TRUE                 1 3              2007-06-07
    ##  4 FALSE       FALSE           TRUE                 1 4              2007-06-07
    ##  5 FALSE       TRUE            FALSE                2 5              2007-06-07
    ##  6 FALSE       TRUE            FALSE                2 6              2007-06-07
    ##  7 FALSE       TRUE            FALSE                2 7              2007-06-07
    ##  8 FALSE       TRUE            FALSE                2 8              2007-06-07
    ##  9 FALSE       TRUE            FALSE                2 9              2007-06-07
    ## 10 FALSE       TRUE            FALSE                2 10             2007-06-06
    ## # ℹ 3,416,228 more rows
    ## # ℹ 18 more variables: location <chr>, county_name <chr>, subject_age <int>,
    ## #   subject_race <fct>, subject_sex <fct>, type <fct>, contraband_found <lgl>,
    ## #   contraband_drugs <lgl>, contraband_weapons <lgl>, contraband_alcohol <lgl>,
    ## #   contraband_other <lgl>, frisk_performed <lgl>, search_conducted <lgl>,
    ## #   search_basis <fct>, reason_for_stop <chr>, vehicle_type <chr>,
    ## #   vehicle_registration_state <fct>, raw_Race <chr>

``` r
fit_q9b <-
  glm(
    formula = outcome ~ subject_race,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q9b %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                               estimate std.error statistic   p.value
    ##   <chr>                                 <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)                           0.613   0.00132     465.  0        
    ## 2 subject_raceasian/pacific islander    0.327   0.00561      58.2 0        
    ## 3 subject_raceblack                     0.142   0.00385      36.8 5.40e-297
    ## 4 subject_racehispanic                  0.337   0.00406      83.0 0        
    ## 5 subject_raceother                     0.465   0.0220       21.1 7.60e- 99
    ## 6 subject_raceunknown                   1.13    0.0216       52.2 0

``` r
fit_q9c <-
  glm(
    formula = outcome ~ subject_race + subject_sex,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q9c %>% tidy()
```

    ## # A tibble: 7 × 5
    ##   term                               estimate std.error statistic   p.value
    ##   <chr>                                 <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)                           0.690   0.00156     441.  0        
    ## 2 subject_raceasian/pacific islander    0.309   0.00562      55.0 0        
    ## 3 subject_raceblack                     0.130   0.00386      33.8 2.18e-250
    ## 4 subject_racehispanic                  0.316   0.00407      77.7 0        
    ## 5 subject_raceother                     0.461   0.0222       20.8 6.18e- 96
    ## 6 subject_raceunknown                   1.78    0.0583       30.6 1.23e-205
    ## 7 subject_sexfemale                    -0.232   0.00247     -93.8 0

**Observations**:

- It’s hard to compare differences between counties because there are so
  many of them, but there do appear to be significant differences, such
  as Nantucket being a lot more likely for an arrest to occur.
- There likelihood of a worse outcome during a stop is influenced by the
  subject’s race, but surprisingly Asian, Hispanic, and other races are
  more influenced than Black drivers.
  <!-- - I also tried adding in sex/gender to see how that might influence outcomes, and unsurprisingly female drivers tend to receive better outcomes than male drivers. -->

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
