SQL-based language for querying cubes.

Go to [CubeSQL.ebnf](../blob/master/CubeSQL.ebnf) for formal definition. Copy & paste the EBNF into http://www.bottlecaps.de/rr/ui to see pretty diagrams.

## Example cubedef
```sql
dim recv TIME;

dim yob <1900,2015>;
dim commune CHAR[7];
dim locality {"Warszawa", "Kraków", "Poznań"};
dim pesel CHAR[11];

mea signatures <0,1000000>;
mea applications <0,100000>.
```

## Example query
```sql
SELECT
	locality, yob, SUM(signatures)
WHERE
	yob IN <1980, 1997)
AND
	locality IN {"Warszawa", "Kraków"}
AND
	pesel[10] IN {1, 3, 5, 7, 9}
```

Note: GROUP BY is unnecessary, as we automatically group by all selected dimensions (and merge everything if no dimension is selected).