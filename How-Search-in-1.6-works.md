Now imagine you have 1 zim file and its idx folder. You can perform 2 type of search, title search (searchSuggestionSmart) and indexed search (xapian). You may get very different results from them, since they work very differently. 

So the question is, how do we get the best of both worlds?

## Step 1: Perform both searches
Perform both searches and get an array of results from each search. So now you have two arrays, both containing objects like this:

```
class SearchResult {
    let bookID: String
    let title: String
    let path: String?
    let snippet: String?
}
```

## Step 2: Create hash table
When performing title & indexed searches using a search term, it is likely that you may get the same article twice. We create a [title: SearchResult] or [path: SearchResult] dic/hash to get rid of article that appeared twice. In 1.6 BUILD 705, I use [title: SearchResult]. And choose to get rid of title search result and keep xapian search result if needed, since xapian results have snippets.

## Step 3: Calculate Levenshtein distance
We now need a proper way to sort SearchResult objects from the dic/hash above. We don't want to use caseInsensitiveCompare on title, that'd be the same as title search. So we need to create a new metric. 

In 1.6 I use [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance)