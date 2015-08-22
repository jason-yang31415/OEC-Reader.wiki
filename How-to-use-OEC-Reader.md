## v0.3.0 and After

Search by typing into the search box.

Filter the search by checking / unchecking the boxes next to "system", "star", and "planet".

Click the sync icon at the top left to update the database. (This is equivalent to `update,parse,serialize`).

## v0.2.0 and Before

Type `search (keywords) [-system | -star | -planet]` to search for a star system, star, or exoplanet. Searches are not case-sensitive.

Enter the number preceding an option to view that option. Enter `home` at any point to go back to the home view.

***

Type `update` to download and extract the latest data file.

Type `parse` to parse the data file.

Type `serialize` to export data to data.ser after parsing.

Type `deserialize` to import data from data.ser.

Type `exit` to quit.

***

Multiple commands can be executed with one command. For example, `update,parse,serialize` will update the data, parse it, then export it to data.ser with one line.

***

Try typing `search earth`.