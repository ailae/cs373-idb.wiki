# Searching the Database
## TSVectors

In order to actually implement the search functionality, we looked at many options. We found that PostgreSQL supports tsvectors, which would enable highly refined searches that account for slight variances in spelling, duplicates, etc. We found a guide online, written by Noufal Ibrahim, about how we could use them with SQLAlchemy [here.](http://nibrahim.net.in/2013/11/29/sqlalchemy_and_full_text_searching_in_postgresql.html) We based our code on this design.

Essentially, we create a "UserDefinedType" called TsVector, and then we create a column of type TsVector in each of our models. Following the declaration of each table, we create a trigger that updates the tsvector column in the model after certain columns are changed or updated. We listen for changes to the columns with the event.listen() function, which executes the trigger on every change to the table. These columns are selected based on the attributes we want to search through. For example, in Genre we want to search through the name and description columns, so our trigger looks through "name" and "description" when populating the tsvector column.

##Queries

Once we had our tsvectors set up, we wanted to actually perform the search in our database. When a user searches for something, we first take the entire string and convert it to all lowercase. Then we call split() to break it into a list of words.

###"And" and "Or" Searching
Once we have the list of words available, we perform two queries on each model. Both have a very similar structure, with only one difference: one is 'and-ing' all of the words, one is 'or-ing' them. Overall, both are generally standard queries which filter the results by calling the match() function on the tsvector column. This function accepts a string and converts it to a tsquery that can be checked against the tsvector.

###Highlighting Results

We wanted to highlight the matching values in our results, so we used the PostgreSQL ts_headline() function. For each column that we're searching through (in each model) we add a column to our query that holds the results of the ts_headline() function for that column. We then pull from these columns when we populate our results page. This allows us to display every match found.