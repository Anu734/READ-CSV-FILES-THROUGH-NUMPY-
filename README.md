# READ-CSV-FILES-THROUGH-NUMPY-
Read CSV Files A simple way to store big data sets is to use CSV files (comma separated files). 
CSV files contains plain text and is a well know format that can be read by everyone including Pandas. 
In our examples we will be using a CSV file called 'data.csv'.  Download data.csv. or Open data.csv
 ## Example:
 ## Load the CSV into a DataFrame:
import pandas as pd
df = pd.read_csv('data.csv')
print(df.to_string()) 
## EXAMPLE -2 
## Print the DataFrame without the to_string() method:
import pandas as pd
df = pd.read_csv('data.csv')
print(df) 
The number of rows returned is defined in Pandas option settings.
You can check your system's maximum rows with the pd.options.display.max_rows statement.
Check the number of maximum returned rows:
import pandas as pd
print(pd.options.display.max_rows) 
