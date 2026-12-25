# HR Analytics Dashboard

A Power BI report that looks at who leaves a company, and which groups leave most often.

[Download the .pbix](HR_Analytics_Dashboard.pbix)

## Key findings

Overall attrition is **16.1%** (237 of 1,470 employees).

| Group | Attrition rate |
|---|---|
| Sales Representatives | 39.8% |
| Employees working overtime (10.4% without) | 30.5% |
| Job level 1 | 26.3% |
| Single employees | 25.5% |
| Frequent business travellers | 24.9% |

These are associations in the data, not proof that any factor causes people to leave.

## Screenshots

### Overview

![Overview page](assets/overview.png)

### Employee demographics

![Employee demographics page](assets/demographics.png)

### Why people leave

![Why people leave page](assets/why-people-leave.png)

## Report pages

1. **Overview**: headcount, leavers, average age, monthly income and tenure, and attrition by department and age.
2. **Employee demographics**: headcount by gender, education, age and job role.
3. **Why people leave**: attrition rate by overtime, job role, job level, marital status, business travel and job satisfaction.

Slicers for Department, Job Role, Gender and Over Time stay in sync across pages.

## Model

One table, `HR_Employee_Attrition`, with these measures:

- `TotalEmployees`
- `Average Age`
- `Average Salary` (monthly income)
- `Average Tenure` (years at company)

[measures.dax](measures.dax) holds suggested additions that are not yet in the model.

## Data

[HR-Employee-Attrition.csv](HR-Employee-Attrition.csv) is the IBM HR Analytics Employee Attrition & Performance sample, a fictional dataset.

The data is stored inside the `.pbix`, so the report opens as is. To refresh it, point the source at your copy of the CSV under **Transform data > Data source settings**.

## Author

Amisha Tiwarekar

## License

The code and report are under the [MIT License](LICENSE). The license does not cover the dataset.
