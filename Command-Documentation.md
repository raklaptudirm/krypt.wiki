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
## `krypt
# Session Functions:
These are commands that can only be run from a krypt session after login.
