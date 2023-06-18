# List of command and their behaviour
_?_ = optional
_<>_ = argument
_()_ = boolean
_//_ = hint
 ### GET -> gets value or name based on first argument and path
  - Syntax: "GET <arg1=(name or value or json)> '<path>'"
  - Example: "GET value 'database/document/field'" -> gets value from field: "field"
  - Aliases: GET, FETCH, GRAB
***
 ### SET -> sets value of name based on first argument, path and value argument
  - Syntax: "SET <arg1=(name or value)> '<path>' '<valueArgument>'"
  - Example: "SET value 'database/document/field' 'new value'" -> sets value: "new value" to field: "field"
  - Aliases: SET, INSERT, CHANGE
***
 ### CREATE -> creates item based on first argument and path
  - Syntax: "CREATE <arg1=(database or document or field)> '<path>' '<?arg2=/field_value/>'"
  - Example: "CREATE field 'database/document/new field'" -> creates field: "new field"
  - Aliases: CREATE, MAKE
***
 ### DELETE -> deletes item based on path
  - Syntax: "DELETE '<path>'"
  - Example: "DELETE 'database/document/my awesome field'" -> deletes field: "my awesome field"
  - Aliases: DELETE, REMOVE, REM, DEL
***
 ### MANAGE -> manages the server
  - Syntax: "MANAGE <arg1=(users or adduser or removeuser or addpermission or removepermission)> '<arg2=/username/>' '<arg3=/password/>' '<arg4=(get and/or set and/or create and/or delete and/or manage)>'"
  - Example: "MANAGE adduser 'new user' 'user password' 'get;create'" -> creates a user with name: "new user", password: "user password" that has rights to commands: "get" and "manage"