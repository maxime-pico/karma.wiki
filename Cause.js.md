## Description
Page for a specific cause of a company. Showing more details about every Acts. Also the page used when grading.
globalKarma = avg of karmas per cause

## Imports
* { CAUSE_AND_ACTS } from [constants.js](./constants.js)
* [KarmaBubbleAndSlider.js](./KarmaBubbleAndSlider.js) (props: { globalkarma, type: ’company’ })
* [OverviewList.js](./OverviewList.js) (props: { causeNames, causeLogos, causeKarmas, mode })
* [ActAndOpinionPreview.js](./ActAndOpinionPreview.js) (props: { actName, companyName, actDescription })

## Queries
```
query CauseOveriewQuery($companyName: String!) {
  company(companyName: $companyName) {
    causeGrade{
      avgGrades (avg of grades per cause)
    }
  }
}

mutation CauseGradingQuery($companyName: String!, $causeName: String!, $grade: Int!) {
  company(companyName: $companyName) {
    causeGrade({
     gradedTo: Company
     gardedBy: User
     grades: [{Cause_name: Int}, …]
    }
  }
}
```