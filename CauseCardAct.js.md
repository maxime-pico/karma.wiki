## Description
Takes the company name the act and its logo as an input, retrieves the corresponding grading information and displays it

## Queries
```
query GradeOverviewQuery($companyName: String!) {
    company(companyName: $companyName) {
      ActGrade(Act: $act){
        avgGrades (avg of grades per act)
      }
      Opinion{
        count
      }
    }
  }
```