## Description
Displays the list of opinions of an act of a company and allows one to be able to grade the act by writing a new opinion or affiliating its grade to an existing opinion
* Retrieves the causeName from the page path and uses it to pull the actNames and actLogos info
* Retrieves the companyName from the page path and uses it for the query
* Retrieves the actName from the page path and gets the index of the act name for the mode parameter
* Retrieves tags and filters from the page path as well

## Imports
* { CAUSE_AND_ACTS } from constants.js
* OverviewList.js (props: { actNames, actLogos, actKarmas, mode })
* FilterList.js (props: { setFilter(), setSortBy(), tags })
* OpinionsPreview.js (props: {opinion})
* PandaSilder.js (props: { setKarma() })

## Queries
```
query ActOveriewQuery($companyName: String!) {
  company(companyName: $companyName) {
    actGrade{
      avgGrades (list of avg grades per act)
    }
  }
}
query OpinionList($actName: String!, $orderBy: OpinionOrderByInput, $filter: String){
  opinion(regardingWhat: $actName, orderBy: $orderBy, filter: $filter){
    title
        text
        tags
        affiliations{
          count
        }
        [sources]
        writtenBy{
          name
          picture
        }
      }
    }
  }
}
```