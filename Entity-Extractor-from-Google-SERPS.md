Goal:

Find the alignment of search terms to the top keywords, phrases in result documents

Input:

1. A search string (for example: "What is AI")
2. Key word/phrase count (n)

Output:

1. List the top n unigrams, bigrams, trigrams in the search result pages by frequency (aka SERPs)

Process:

1. Get the search term/expression
1. Perform a Google query
1. Get the results
1. For each result page, extract text
1. Split text into sentences
1. For each sentence, extract terms (unigrams/bigrams/tri-grams)
1. Count the term frequency for each document (search result page)
1. Store it in a dictionary or database
1. Create a report of the top n terms in the descending order of frequency


