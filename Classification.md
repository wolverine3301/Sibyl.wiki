# Classification
## Models
All models in this folder are responsible for predicting labels, such as green red or blue. These models can use any data to predict a categorical target variable, NOT a continuous one. for prediction of a continuous see forecasting. These models are capable of predicting multiple target columns.

All models have the following methods as standard:
* train(dataframe) - this method formats the dataframe to train a model. the target columns must be set to type 'T' before hand.
* probability(row) - given a row from a dataframe( with the target columns removed) will give probabilities for each target and the chances of falling into each category within it.
### Structure:
HashMap<String , HashMap<Object, Double >> ==> first String = target column name , it will give you a hashmap which has:
Object = each unique value the target can take on , it will give you a Double = the probability.
### Example: you have a table and are trying to predict a column called color. there are only 3 colors (green red blue).
HashMap<"Color">  ==>  (HashMap<"Red"> , HashMap<"Green"> , HashMap<"Blue"> ) ==> HashMap<"Red"> = 0.5



