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
* **ArrayList\<Column\>** columns - the array list of column objects
* **ArrayList\<Row\>** rows - the array list of rows
* **ArrayList\<String\>** columnNames - an arraylist of all the column names
* **ArrayList\<Character\>** columnTypes - an arraylist of char's that specify each columns type
* **ArrayList\<Integer\>** numericIndexes - an array list specifying numeric columns, used for easily grabbing columns for functions that are only applicable for numeric data.
* **ArrayList\<Integer\>** categoricalIndexes - an array list specifying categorical columns, used for easily grabbing columns for functions that are only applicable for categoical data
* **ArrayList\<Integer\>** targetIndexes - an array list specifying target columns
# Column
* Container for a column of data
* Specifically is an array list of Particle objects
## Column Attributes
* **type** _char_ - Signifies the type of data in a column for knowing what actions can be taken on it.

types include: 'T' = target , 'M' = meta , 'C' = categorical , 'G' = user object , 'O' = ordinal , 'N' = numerical
* **name** _String_ - name of the column.
* **columnLength** _int_ - length of the column
* **uniqueValues** _Set\<Object\>_ - a set showing all unique items/values in a column
* **totalUniqueValues** _int_ - the number of unique items/values within a column
* **uniqueValueCounts** _HashMap\<Object,Integer\>_ - a hashmap with all unique items/values and their count of occurrences. 
* **mode** _Object_ - the most occurring item/value
### The following are only applicable for numerical columns and for others will be 0 or NAN
* **mean** _double_ - the mean
* **sum** _double_ - the sum
* **median** _double_ - the median
* **variance** _double_ - the variance
* **std** _double_ - the standard deviation
* **entropy** _double_ - the entropy

all of these attributes are calculated on construction of a column.