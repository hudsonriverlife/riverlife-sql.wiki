Welcome to the riverlife-sql wiki!

**Formatting for the CSV files: **
The code is very sensitive and the CSV files need to be prepared just right so it can be read. Here is a list of rules for your CSV files: 
* The "Name" Column cannot have: commas, parenthesis, straight line | , rounded brackets {}, or square brackets [], or (). 
* Columns that are dedicated to numbers only (data, methods, etc.) cannot have any symbols (> < =) or letters 
* For the text fields, no single quote ' and no comma ',' are allowed.
* If the field is time and you don't know the time, don't put 'NR' but null instead.
* if using pgAdmin, no need to include the oid column or XYZ_id_integer that are just sequential order from previous in your CSV files 
* organize your CSV files as Bruce/Laurel has done 
* When naming your CSV files or folders, do not use spaces. You can use an underscore _ or no spaces at all 
* Physical.csv: no decimal allowed in wind_beaufort and wind_direction columns.
* Chemistry.csv: no text value in the columns of 'Nitrates ppm', 'Phosphates ppm', 'Alkalinity ppm'. It has to be decimal or leave it empty.
                 no symbols '>' or '<' in column pH, 'Nitrates ppm', 'Phosphates ppm', 'Alkalinity ppm'.