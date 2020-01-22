# DataFrame
* is the main object in saga
* made for easy data manipulation
* is composed of an ArrayList of column and Row objects
* has several other attributes used for statistics and other functions
* These Attributes are constructed upon creation of the data frame because, it saves run time cost, and they are heavily used throughout many of the packages.
## Data Frame Attributes
* **String** DataFrameName - used to name a DataFrame for ID or presentation purposes.
* **Int** numRows - the number of rows
* **Int** numColumns - the number of columns
* **ArrayList<Column>** columns - the array list of column objects
* **ArrayList<Row>** rows - the array list of rows
* **ArrayList<String>** columnNames - an arraylist of all the column names
* **ArrayList<Character>** columnTypes - an arraylist of char's that specify each columns type
* **ArrayList<Integer>** numericIndexes - an array list specifying numeric columns, used for easily grabbing columns for functions that are only applicable for numeric data.
* **ArrayList<Integer>** categoricalIndexes - an array list specifying categorical columns, used for easily grabbing columns for functions that are only applicable for categoical data
* **ArrayList<Integer>** targetIndexes - an array list specifying target columns
