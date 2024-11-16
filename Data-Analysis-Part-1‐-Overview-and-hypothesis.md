# Project 4. Impact of the number of database updates on long term database availability

## Research Questions

1.     How many databases have a  very high number of published updates (more than 5 updates), a medium number of updates ( 2 to 5 updates) , and no updates

**Hypothesis** : Databases with more current updates are more accurate and relevant because they reflect the latest information.

**Methods**  : Retrieve the number of databases that have a high number of updates , medium number of updates and no updates and compare them between each other.


**Potential Visualization** : A line plot would be more effective to show the trends in the database over time.

2.     How many databases (published more than 10 years ago) have recent updates ( updates in the past 10 years).

**Hypothesis** :  This shows that the older databases are still  actively maintained to reflect the latest information

**Methods** :Distribution of database of database according to their recent update.

**Potential Visualization** Histogram Or box plot can be used

3.     What is the proportion of available/Unavailable with high ,medium or No Update

**Hypothesis** : Among the databases a significant amount would have received an update, indicating that the older databases are still maintained.
 
**Methods**:   Number of unavailable and available should be collected based on their update status.

**Potential Visualization** : A piechart can be used 

##  Dataset description:

2355 Entries ( 1 Entry per Database in DB_JL Dataset)

Dataset never available online were excluded from the dataset

##  Variables include:

db_id,resource_name,first_publication,last_publication,available_2024,Nb_of_articles