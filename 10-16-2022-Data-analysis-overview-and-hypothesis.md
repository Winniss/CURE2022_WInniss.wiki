# Project 1. Evolution of databases creations and discontinuations

## Research Aim : 
Understand the evolution from 1995 to 2022 of databases creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

**Hypothesis** : The proportion of new databases published each year will increase over time.

**Methods** : Number of new databases published each year.

**Potential visualizations**: Bar chart

2. What is the evolution over time of the number of databases discontinued each year?

**Hypothesis** : The proportion of databases discontinued each year will decrease over time.

**Methods** : Number of databases discontinued each year.

**Potential visualizations**: pie chart 

3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long did these databases were available ?

**Hypothesis** : There will be a higher number of discontinued databases that were maintained for at least 5 years or more. 

**Methods** : Number of discontinued databases that were maintained for 5 years or more and the number of databases that were discontinued before 5 years.

**Potential visualizations**: scatter plot

## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine