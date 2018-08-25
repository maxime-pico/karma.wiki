## Description
Displays the list of opinions of an act of a company and allows one to be able to grade the act by writing a new opinion or affiliating its grade to an existing opinion
* Retrieves the causeName from the page path and uses it to pull the actNames and actLogos info
* Retrieves the companyName from the page path and uses it for the query
* Retrieves the actName from the page path and gets the index of the act name for the mode parameter
* Retrieves tags and filters from the page path as well

## Imports
* { CAUSE_AND_ACTS } from [constants.js](./constants.js)
* [OverviewList.js](./OverviewList.js) (props: { actNames, actLogos, actKarmas, mode })
* [FilterList.js](./FilterList.js) (props: { setFilter(), setSortBy(), tags })
* [OpinionsPreview.js](./OpinionsPreview.js) (props: {opinion})
* [PandaSlider.js](./PandaSlider.js) (props: { setKarma() })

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

mutation ActGradingMutation($affiliatedTo: ID!) {
  actGrade(gradedTo: $companyName, affiliatedTo: $opinionID, gradedBy: $user, act: $actName, grade: $grade) {
     gradedTo: company
     affiliatedTo: $opinionID
     gardedBy: user
     act: actName
     grade: grade
    }
  }
}

mutation PublishOpinionMutation($title: String!, $text: String!) {
  opinion(regardingWho: $companyName, regardingWhat: $actName, title: $title, text: $text, sources: $sources, tags: $tags writtenBy: $user) {
    RegardingWho: Company
    RegardingWhat: ENUM (Acts)
    Title: String
    Text: String
    Sources: [String]
    Tags: [String]
    WrittenBy: User
    Affiliations: [Affiliation]
  }
}
```