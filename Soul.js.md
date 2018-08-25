## Description
* Company page, calls all the needed components to display grading information as well retrieving the karma per cause so that it gets passed down as a prop. Gets the company companyName from the page link. Gets the causeName from mapping the Grade Object 
* globalKarma = avg of karmas per cause
* causeName = cause_name from avgGrades
* causeLogo = logo equivalent of cause name retrieved thanks to the CAUSE_AND_ACTS
* causeKarma = avg grade for a specific cause
* causeKarmaDistributions = table with the percentage distribution of grades (ex: [10, 30, 50, 8, 2]) per cause

## Imports
* { CAUSE_AND_ACTS } from constants.js
* [KarmaBubbleAndSlider.js](./KarmaBubbleAndSlider.js) (props: { globalkarma, type: ’company’ })
* [OverviewList.js](./OverviewList.js) (props: { causeNames, causeLogos, causeKarmas, mode: 0 })
* [SoulExplanation.js](./SoulExplanation.js)
* [CauseCard.js](./CauseCard.js) (props: { causeName, causeLogo, causeKarma, companyName})

## Queries
```
query CauseOveriewQuery($companyName: String!) {
    company(companyName: $companyName) {
      causeGrade{
        avgGrades (avg of grades per cause)
        gradesDistribution (distribution of grades per cause)
      }
    }
  }
```