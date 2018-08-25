## Description
Loads the an acts and their details for a specific cause for a specific company as well as a preview of the top opinions.
* topTags = top 10 tags from the top opinions
* opinions = list of opinions retrieved from query

## Imports
* [ActPreview.js](./ActPreview.js) (props: { actName, opinionCount, topTags, avgGrade, actDescription })
* [OpinionsPreview.js](./OpinionsPreview.js) (props: { opinions, mode: ’short’ })

## Queries
```
query ActOveriewQuery($companyName: String!) {
  company(companyName: $companyName) {
    actGrade(act: $actName){
      avgGrade
    }
    opinions(regardingWhat: $actName){
      count (total existing opinions)
      (skip: 0, first: 5, orderBy: Affilitations_DESC){
        title
        text
        tags
        affiliations{
          count
        }
        writtenBy{
          name
          picture
        }
      }
    }
  }
}
```