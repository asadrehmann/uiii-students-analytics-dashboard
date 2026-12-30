# UIII Students Analytics Dashboard

An interactive dashboard exploring student diversity and demographics at Universitas Islam Internasional Indonesia (UIII), built with Google Forms, Google Sheets and Google Data Studio (formerly Looker Studio).

## Objectives

- Collect student demographic information through a voluntary questionnaire
- Organise the responses in a form that can feed a dashboard
- Show international and national representation, gender, degree programme, faculty and intake year
- Demonstrate an end-to-end workflow from data collection to visualisation

## Workflow

```mermaid
flowchart LR
    A[Google Forms<br>voluntary responses] --> B[Google Sheets<br>data source] --> C[Data Studio<br>interactive dashboard]
```

## Data

Students voluntarily submitted their information through a Google Form. The fields are Timestamp, Country of Origin, Gender, Degree Program, Faculty and Intake Year. See the [data dictionary](documentation/data_dictionary.md).

Individual responses are **not** published in this repository. See [privacy](documentation/privacy.md).

## Dashboard features

- Student representation by country of origin, international and national
- Gender distribution
- Distribution across degree programmes
- Distribution across faculties
- Enrolment across intake years, as reported by respondents

## Screenshots

![UIII Students Analytics Dashboard overview](dashboard/screenshots/overview.png)

_Names of countries with a single respondent are hidden in this image to protect privacy._

## Findings

Based on **32 responses**, as shown in the dashboard screenshot.

| Area | Result |
|---|---|
| Countries of origin | 10 |
| International / Indonesian respondents | 29 (90.6%) / 3 (9.4%) |
| Largest country group | Pakistan, 16 (50%) |
| Degree level | Master's 26 (81.3%), PhD 6 (18.8%) |
| Largest faculties | Islamic Studies 12 (37.5%), Economics and Business 8 (25%) |
| Other faculties | Social Sciences 5, Education 4, Science and Technology 3 |
| Intake year | 2025: 15, 2024: 13, 2023: 2, 2022: 2 |
| Gender | Male respondents outnumber female respondents |

These figures describe the students who responded, not the whole UIII student body.

## Potential value

With wider and regularly updated participation, a dashboard like this could help:

- Student services plan orientation, language and cultural support
- International offices see which countries are represented
- Faculties view the mix of students across programmes and intakes
- Researchers frame questions about diversity in higher education

These are possible uses. The project has not been evaluated for any of them.

## Skills demonstrated

Survey-based data collection · Data organisation · Descriptive analytics · Dashboard design · Data visualisation · Documentation

## Documentation

- [Project overview](documentation/project_overview.md)
- [Methodology](documentation/methodology.md)
- [Data dictionary](documentation/data_dictionary.md)
- [Limitations](documentation/limitations.md)
- [Privacy](documentation/privacy.md)

## Author

Asad Rehman, Master's student in Data Science, UIII

This is a student portfolio project. It is not an official UIII publication.
