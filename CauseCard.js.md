## Description
Receives causeName, causeLogo, causeKarma, companyName and calls all the components needed to display the card of a specific cause (causeName) for a specific company (companyName)

## Imports
* [CauseCardTitle.js](./CauseCardTitle.js) (props: {causeName, causeLogo})
* [KarmaBubbleAndSlider.js](./KarmaBubbleAndSlider.js) (props: { causeKarma, type: ’company’ })
* [GraphHover.js](./GraphHover.js) (props: {causeKarma, causeKarmaDistribution})
* [CauseCardActList.js](./CauseCardActList.js) (props: {causeName, companyName})