# PageRank

- [Introduction](#introduction)
- [Distinctiveness and Complexity](#distinctiveness-and-complexity)
- [Functions](#functions)
- [How To Run](#how-to-run)
- [User Guide](#user-guide)

-----------------------------------------------------------------------------
## Introduction

The **Page Rank** is an algorithm to show the importance of a web page. It is usefull for search engines as they place the more important pages higher in the search results than less important pages.
In PageRank’s algorithm, a website is more important if it is linked to by other important websites, and links from less important websites have their links weighted less.

-----------------------------------------------------------------------------
## Distinctiveness and Complexity

**Random Surfer Model**
A page’s PageRank can be described as the probability that a random surfer is on that page at any given time. After all, if there are more links to a particular page, then it’s more likely that a random surfer will end up on that page. Moreover, a link from a more important site is more likely to be clicked on than a link from a less important site that fewer pages link to, so this model handles weighting links by their importance as well.
As a `Markov Chain` model, each page represents a state, and each page has a transition model that chooses among its links at random.
We can start by choosing a page at random, then keep following links at random, keeping track of how many times we’ve visited each page. After we’ve gathered all of our samples, based on a number we choose in advance, the proportion of the time we were on each page might be an estimate for that page’s rank.
To ensure we can always get to every page in the corpus of web pages, we’ll introduce to our model a damping factor d. With probability `d` (where d is usually set around 0.85), the random surfer will choose from one of the links on the current page at random. But otherwise (with probability `1 - d`), the random surfer chooses one out of all of the pages in the corpus at random (including the one they are currently on).

**Iterative Algorithm**
Let `PR(p)` be the PageRank of a given page `p`: the probability that a random surfer ends up on that page. A surfer can reach `p` in two ways (`d` is the damping factor, commonly set to 0.85):
- With probability `1 - d`, by choosing a random page from the `N` total pages.
- With probability `d`, by following a link from another page `i` that links to `p`.
Each page `i` that links to `p` has its own PageRank, `PR(i)`. Divide `PR(i)` by `NumLinks(i)` (the number of links on page `i`) to get the probability that we were on page `i` and chose the link to page `p`. This gives the recursive PageRank formula:
`PR(p) = (1 - d) / N  +  d * Σ [ PR(i) / NumLinks(i) ]`
If we keep repeating this process, calculating a new set of PageRank values for each page based on the previous set of PageRank values, eventually the PageRank values will converge.

-----------------------------------------------------------------------------
## Functions

### crawl(directory)
- Opens the directory containing the HTML pages.
- Builds the path for each file by looping over the files in the directory.
- Uses `Regex` to extract links: finds all `<a ... href="...">` tags and collects the values inside `href="..."`.
- Converts the list of links into a set to remove duplicates, removes any self-links, and stores the result in a dictionary where keys are pages and values are the sets of linked pages.
- Returns a dictionary where each key is a page, and its value is the set of all other pages in the corpus that the page links to.

### transition_model(corpus, page, damping_factor)
- For a given page, calculates the probability distribution of visiting the next page.
- If `corpus[page]` is not empty (the page has outgoing links):
    - Each page in the corpus starts with a base probability of `(1 - damping factor) / N`, where `N` is the total number of pages.
    - Each linked page additionally gets `damping factor / NumLinks(page)`, where `NumLinks(page)` is the number of outgoing links.
- If `corpus[page]` is empty (the page has no outgoing links), the surfer is assumed to jump to any page in the corpus with equal probability `1 / N`.

### sample_pagerank(corpus, damping_factor, n)
- The function accepts a corpus of web pages, a damping factor, and a number of samples.
- The first page is chosen at random from the corpus.
- For each of the remaining samples:
    - The probability distribution of visiting pages from the current page is calculated using the `transition_model function`.
    - The PageRank estimate is updated by maintaining a `running average` of all samples so far.
    - The next page for the surfer is chosen using `random.choices`, where the probability of picking each page depends on the distribution (`weights`).
- After `n` samples, the function returns the estimated PageRank values for all pages.

### iterate_pagerank(corpus, damping_factor)
- The function accepts two arguments: `corpus` and `damping_factor`.
- It initializes a dictionary where each page starts with equal `PageRank = 1/N`, where `N` is the total number of pages.
- Using nested loops, it updates the PageRank values according to the formula:
    - `PR(p) = (1 - d) / N  +  d * Σ [ PR(i) / NumLinks(i) ]`
    - If `each_page` has no outgoing links (dangling node), it is treated as if it has links to every page in the corpus (including itself). Its PageRank is then distributed equally across all pages, divided by `len(corpus)`.
    - If `each_page` contains a link to the `page`, its PageRank contribution is distributed equally across its links, divided by `len(corpus[each_page])`.
- After calculating the new PageRank (scale) for a `page`, the function checks whether the change compared to the previous value is smaller than `0.0005`. If so, the counter is increased by one.
- When the counter equals the total number of pages in the corpus (all pages have converged), the loop stops.
- The function returns a dictionary mapping each page to its final PageRank value.

### main()
- The function checks whether the user provided the correct number of command-line arguments. The second argument (`sys.argv[1]`) specifies the path to the `corpus`.
- It calls the `sample_pagerank` function with three arguments: the `corpus`, `DAMPING = 0.85`, and `SAMPLES = 10000`. The results are printed, showing each page and its PageRank value (using a loop to display the dictionary keys and values).
- It then calls the `iterate_pagerank` function with two arguments: the `corpus` and `DAMPING = 0.85`. The results are printed in the same way, showing each page and its PageRank value.

-----------------------------------------------------------------------------
## How To Run

Follow these steps to set up and run the pagerank.py:

- Navigate to the directory of PageRank.
- Enter python pagerank.py corpus_number (e.g. python pagerank.py corpus0)

-----------------------------------------------------------------------------
## User Guide

- A `corpus` is a collection of pages that link to one another. You must provide the corpus as input when running the program.
- The output consists of two parts: first, the results from `sampling`, and then the results from `iteration`. Each part lists the pages in one column and their corresponding PageRank values in the other.
