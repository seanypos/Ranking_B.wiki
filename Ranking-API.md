# Ranking API
## Table of Contents
* [Querying](https://github.com/seanypos/Ranking_B/wiki/_new#querying)
* [Indexing](https://github.com/seanypos/Ranking_B/wiki/_new#indexing)
* [Link Analysis](https://github.com/seanypos/Ranking_B/wiki/_new#link-analysis)

## Querying
### /ranking **POST**
The ranking endpoint takes in a search query and returns sorted urls that are related to the query.

Request Body:
```JSON
{
    "search_id": int,
    "raw":
    {
        "raw_search": string,
        "raw_tokens": string
    },
    "transformed":
    {
        "transformed_search": string,
        "transformed_tokens": [string],
        "transformed_bigrams": [string],
        "transformed_trigrams": [string]
    }
}
```
Response Body:
```JSON
{

}
```
### /stats **POST**
Used by querying to tell the ranking algorithm which link was clicked for a query.
Request Body:
```JSON
{
    "search_id": int,
    "clickthrough": string
}
```
## Indexing

## Link Analysis