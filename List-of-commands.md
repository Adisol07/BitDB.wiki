# List of command and their behaviour
 ### GET -> gets value or name based on first argument and path
  - Syntax: "GET <arg1=(name or value)> '<path>'"
  - Example: "GET value 'database/document/field'" -> gets value from field: "field"
  - Aliases: GET, FETCH, GRAB
***
 ### SET -> sets value of name based on first argument, path and value argument
  - Syntax: "SET <arg1=(name or value)> '<path>' '<valueArgument>'"
  - Example: "SET value 'database/document/field' 'new value'" -> sets value: "new value" to field: "field"
  - Aliases: SET, INSERT, CHANGE
***
 ### CREATE -> creates item based on first argument and path
  - Syntax: "CREATE <arg1=(database or document or field)> '<path>'"
  - Example: "CREATE field 'database/document/new field'" -> creates field: "new field"
  - Aliases: CREATE, MAKE
***
 ### DELETE -> deletes item based on path
  - Syntax: "DELETE '<path>'"
  - Example: "DELETE 'database/document/my awesome field'" -> deletes field: "my awesome field"
  - Aliases: DELETE, REMOVE, REM, DEL