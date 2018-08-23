## Description
Is displayed in the header (top-left) when user is on a page related to a specific company. Displays the logo, the name, the number of grades (Cause Grades + Act Grades) and opinions of the company. Gets the name of the company from the path

## Imports:
* Link
* WithRouter

## Queries
```
query CompanyOverview($companyName: :companyName!) {
  companies where companyName = $companyName{
    companyName
    logo
    opinions{
      count
    }
    causeGrades{
      count
    }
    actGrades{
      count
    }
  }
}
```