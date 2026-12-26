# STA1 Final Project: Task Split

**Topic:** How fast are sorting algorithms in Python? A benchmark experiment
**Deadline:** 31 December 2026 (one fully executed notebook, in English)

## The plan in short

We timed four sorting algorithms on random lists of 1,000, 2,000, 5,000, 10,000 and 20,000 numbers, 30 times for each combination. The algorithms are merge sort, quicksort and heap sort (written in plain Python) and Python's built-in `sorted()`. That gives 600 measurements in `data/benchmark_times.csv`. Now we analyze them with five methods from five different sessions.

Everything goes into one notebook, `final_project.ipynb`, because that is what we hand in. Sections 1 and 2 and the data are done. Every other section already has its heading and a short "to do" note.

## Shared rules (everyone follows these)

- **Notebook:** only work in your own sections of `final_project.ipynb`. Don't change sections 1 and 2 or the code cells that collect the data.
- **Editing at the same time:** git can't merge two edited versions of a notebook. Either take turns, or work in a copy (`final_project_yourname.ipynb`) and paste your cells into the real notebook when you're done.
- **Data:** don't delete the files in `data/`. If `benchmark_times.csv` is missing, the notebook runs the whole experiment again and all the numbers change. Load the data with `times` (already loaded in section 2), or with `pd.read_csv("data/benchmark_times.csv")`.
- **Columns:** `run`, `algorithm` (`merge sort`, `quicksort`, `heap sort`, `sorted()`), `n`, `time_s` (seconds)
- **Fixed list size:** use `n = 10,000` for Q1 to Q4, as planned in section 1
- **Random seed:** use `SEED` (2026) whenever you need random numbers, for example in the bootstrap
- **Significance level:** 0.05
- **Text and code:** text goes in Markdown cells, code goes in code cells. Keep the text simple, and explain every statistics term the first time it appears.
- **Each method section** already has three subheadings:
  1. Method and assumptions, and whether the assumptions hold
  2. Results, explained in words and not only printed output
  3. Interpretation: what the result means for our question
- **AI use:** write down any AI tool you use, what you used it for, and what you changed. Person 3 collects these notes into section 10.

## Person 1 (Sebastian Halas): plan, design and data. Done

- [x] Section 1: the main question, the subquestions Q1 to Q5, the hypotheses, and which analyses are planned
- [x] Section 2: the study design (same list for every algorithm, random order, warm-up, garbage collector off, results checked)
- [x] Experiment code inside the notebook, with the data saved to `data/benchmark_times.csv` and the computer details in `data/benchmark_setup.txt`
- [x] Notebook layout: title, names, table of contents, the "who did what" table, and headings for every section
- [ ] Fill in the names in the "who did what" table once we know who is Person 2, 3 and 4

## Person 2: data check, descriptives and distribution

Due 29 Dec. You also do the final run on 30 and 31 Dec.

- [ ] **Section 3, Data check:** look for odd values and timing spikes, and decide what to do with them. The data looks clean, but check the largest times. For example, the slowest quicksort run at n = 20,000 is about 2 ms above the mean.
- [ ] Make a summary table (mean, median, standard deviation, min, max) for each algorithm and list size
- [ ] Plots:
  - boxplot per algorithm at n = 10,000
  - histogram of run times
  - time against `n` for each algorithm
- [ ] **Section 4 (Q1, Session 4):** at n = 10,000, check whether the run times look normal (histogram and QQ-plot). Say whether they are skewed and what that means for the other methods.
- [ ] **30 and 31 Dec:** restart the kernel and run the whole notebook from top to bottom. Check that there are no errors and that every output is visible.

## Person 3: confidence intervals and paired test

Due 29 Dec

- [ ] **Section 5 (Q2, Session 6):** a 95% confidence interval for the mean run time of each algorithm at n = 10,000
  - add a bootstrap interval as well, using `SEED`
  - compare the two kinds of interval
- [ ] **Section 6 (Q3, Session 8):** paired t-test of merge sort against quicksort at n = 10,000
  - pair the two times by `run` (both algorithms sorted the same list in each run)
  - the difference is merge sort time minus quicksort time
  - the hypotheses are already in section 1 (two-sided)
  - check whether the differences look roughly normal
  - report the p-value and a confidence interval for the mean difference
- [ ] **Section 10, AI use:** collect everyone's AI notes and write the section

## Person 4: ANOVA and regression

Due 29 Dec

- [ ] **Section 7 (Q4, Session 9):** one-way ANOVA of merge sort, quicksort and heap sort at n = 10,000 (leave `sorted()` out, as explained in section 1)
  - check equal spread and normality of the residuals
  - if the spread differs a lot, use `log(time)` instead
  - add a Tukey post-hoc test to see which pairs differ
  - discuss that the groups are not fully independent, because all algorithms sorted the same lists
- [ ] **Section 8 (Q5, Session 10):** regression of merge sort time on n·log2(n), using all five list sizes
  - plot the residuals and comment on them
  - interpret the slope
  - if you also try the other algorithms, mark that as exploratory
- [ ] **Section 9, first draft:** write the recommendation (which algorithm to use and when) and the limitations
  - typical limitations: one laptop, one Python version, only random lists, timing noise
  - "more data needed" doesn't count

## Together

- [ ] **30 Dec:** everyone reads the whole notebook, and we finish section 9 together
- [ ] **31 Dec:** final rerun, everyone checks it once more, then we hand in on itslearning

Before the exam, read all the sections, not only your own. The oral exam can ask any of us about any part of the project.
