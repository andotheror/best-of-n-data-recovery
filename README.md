# What Does Best-of-n Data Hide? Learning the Original Distribution from Selected Samples

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/what-does-best-of-n-data-hide-learning-the-original-distribution-from-selected-samples.html) | [DOI](https://doi.org/10.5281/zenodo.25680213)

What can be learned about the original distribution when a data set contains only the best of n candidates, and what else should be stored?

Each of N records is the highest-reward item among n draws from a distribution on k items. For n ≥ 3 and known reward order, the minimax total variation error is of order (k/N)^(1/n), so selection quickly hides the lower part of the distribution. Storing one uniformly chosen loser with each winner gives a simple unbiased estimator with error √(k/N), for any selection rule and without knowledge of the rewards. If the rank of the stored loser rotates, the error is √(k/N)·min{1, √k/n^(1/4)}, which is optimal among ranks fixed in advance.

Keywords: best-of-n sampling, selection bias, distribution estimation, order statistics, ranked set sampling, preference data, minimax rates
