Many applications require access to a database, so this class is here to make interacting with the database as easy and as hassle free as possible.

>  Please note that currently only the `MySQL` database type on the default port (3306) is supported.

## Constructor

Before calling the constructor, add a use statement to the top of the file.

	use PersonaClix\Engine\Database;

The constructor can take 6 parameters. A string for the hostname, a string for username, a string for password, a string for database name, an optional string for port number (defaults to 3306), and an optional string for driver (defaults to mysql). These will be used to form a connection to the database.

The specified driver will be checked if exists before use, and upon failure to that will log all available drivers.

Upon connection failure, a PDOException message will be logged using PHP's `error_log()` function.

	$database = new Database( $host, $user, $pass, $name, $port = 3306, $driver = "mysql" );

## select()

Perform a SELECT query.

Takes 3 parameters. The first parameter is an array of fields to select, the second parameter is a String containing the name of the table to select from, and the third and final parameter is an optional associative array to form the WHERE clause part of the query.

	$results = $database->select( ['*'], 'some_table', ['column' => 'value', 'this' => 'that'] );

Returns an associative array of all results found or simply an empty array if none.