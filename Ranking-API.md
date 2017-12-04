# Ranking API
## Table of Contents
* [Querying](https://github.com/seanypos/Ranking_B/wiki/Ranking-API#querying)
* [Indexing](https://github.com/seanypos/Ranking_B/wiki/Ranking-API#indexing)
* [Link Analysis](https://github.com/seanypos/Ranking_B/wiki/Ranking-API#link-analysis)

## Querying
### /ranking **POST**
The ranking endpoint takes in a search query and returns sorted urls that are related to the query.

Request Body:
```JSON
{
    "search_id": int,
    "raw":
    {
        "raw_search": "<raw_search_query>",
        "raw_tokens": "<raw_tokens>"
    },
    "transformed":
    {
        "transformed_search": "<transformed_search_query>",
        "transformed_tokens": ["<token>"],
        "transformed_bigrams": ["<bigram>"],
        "transformed_trigrams": ["<trigrams>"]
    }
}
```
Response Body:
```JSON
{
    "search_id": int,
    "ranking": [
        {
            "url": "<url>",
            "rank": int,
            "positions": {
                "token": "<token>",
                "location": [int]
            }
        }
    ]
}
```
### /stats **POST**
Used by querying to tell the ranking algorithm which link was clicked for a query.
Request Body:
```JSON
{
    "search_id": int,
    "clickthrough": "<url>"
}
```
## Indexing
We will receive relevant links and token information from Indexing by sending their API a POST request.
```JSON
{
    "tokens": ["<token>"]
}
```
Expected Response Body:
```JSON
{
    "returnCode": int,
    "error": "<error string>",
    "documents": [
        {
            "documentID": "<url>",
            "wordCount": int,
            "pageLastIndexed": "<yyyy-mm-dd>",
            "importantTokenRanges": [
                {
                    "fieldName": "<token>",
                    "rangeStart": int,
                    "rangeEnd": int
                }
            ]
        }
    ],
    "tokens": [
        {
            "token": "<token>",
            "ngramSize": int,
            "documentOccurences": [
                {
                    "documentID": "<url>",
                    "locations": [int]
                }
            ]
        }
    ]
}
```

## Link Analysis
We will receive PageRank information from Link Analysis by sending their API a POST request.
Request Body:
```JSON
{
    "webpages": ["<url>"]
}
```
Expected Response Body:
```JSON
{
    "webpages": [
        {
            "webpage": "<url>",
            "pageRankValue": double,
            "dateLastUpdated": "yyyy-mm-dd",
            "frequency": "<frequency>"
        }
    ]
}
```