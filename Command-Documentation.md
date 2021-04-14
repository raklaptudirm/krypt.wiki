# `INCOMPLETE`
# Global functions:
These commands are supposed to be run directly from the terminal and not inside a Krypt session.
## `krypt version`
Prints out the current version of Krypt. This version number is available in `\package.json`.

> Expected number of Arguments - `0`
```
$ krypt version
v4.0.0
```
## `krypt license`
Prints out the Krypt license. Krypt is distributed under the [MIT License](https://choosealicense.com/licenses/mit/).

> Expected number of Arguments - `0`
## `krypt make`
Generates a password and prints it.

> Expected number of Arguments - `0-1`

Flags | Use
------|----
`nil`|Generate a `non-wordy` password.
`--wordy`|Generate a `wordy` password.
```
$ krypt make --wordy
pallguldenbeleperzoospore
[VERY STRONG][No Occurances]
```
## `krypt strength <password>`
Check the strength of the given password.

> Expected number of Arguments - `1`

Argument|Use
--------|---
`<password>`|The password to strength check

```
$ krypt strength qwerty
[VERY WEAK][Occurances:3993346]
Time required to break password: less than a second
Warning: This is a top-10 common password
Suggestions: Add another word or two. Uncommon words are better.

$ krypt strength ;afLynNyz5;0
[VERY STRONG][No Occurances]
Time required to break password: centuries
```
## `krypt new`
Create a new Krypt Database.

> Expected number of Arguments - `0`

```
$ krypt new
Enter database name: database_0
Added new database.
```

## `krypt rename <db_rename>`
Rename an existing database.

> Expected number of Arguments - `1`

Argument|Use
--------|---
`<db_name>`|Name of the database

```
$ krypt rename database_
Enter new name: newName
Renamed database_0 to newName.
```

## `krypt delete <db_name>`
Delete an existing database.

> Expected number of Arguments - `1`

Argument|Use
--------|---
`<db_name>`|Name of the database

```
$ krypt delete database_0
Delete the database_0 database? (yes): yes
Deleted database_0 database.
```

## `krypt list`
List all the existing databases.

> Expected number of Arguments - `0`

```
$ krypt list
database_0
database_1
database_2
database_3
database_4
database_5
```

## `krypt switch <db_name>`
Switch your active database.

> Expected number of Arguments - `1`

Argument|Use
--------|---
`<db_name>`|Name of the database

```
$ krypt switch database_0
Switched to database_0 database.
```

## `krypt current`
Get the active database.

> Expected number of Arguments - `0`

```
$ krypt current
database_0
```

# Session Functions:
These are commands that can only be run from a krypt session after login.
