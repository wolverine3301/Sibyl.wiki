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

# Decision tree
**Strengths and Weakness of Decision Tree approach**
The strengths of decision tree methods are:

* Decision trees are able to generate understandable rules.
* Decision trees perform classification without requiring much computation.
* Decision trees are able to handle both continuous and categorical variables.
* Decision trees provide a clear indication of which fields are most important for prediction or classification.

**The weaknesses of decision tree methods :**

* Decision trees are less appropriate for estimation tasks where the goal is to predict the value of a continuous attribute.
* Decision trees are prone to errors in classification problems with many class and relatively small number of training examples.
* Decision tree can be computationally expensive to train. The process of growing a decision tree is computationally expensive. At each node, each candidate splitting field must be sorted before its best split can be found. In some algorithms, combinations of fields are used and a search must be made for optimal combining weights. Pruning algorithms can also be expensive since many candidate sub-trees must be formed and compared.


