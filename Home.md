Krypt is a secure, versatile, fast. and feature-rich password manager which can be run from your terminal. It applies the latest [security protocols](https://github.com/raklaptudirm/Krypt/wiki/Security) to keep your passwords secure. Installing is as easy as cloning the repo and installing the script globally.
# Global functions:
These commands are supposed to be run directly from the terminal and not inside a Krypt session.
## `krypt version`
Prints out the current version of Krypt.
## `krypt license`
Prints out the Krypt license.
## `krypt make ?wordy`
Generates a password and prints it.
# Enable 2 factor Authentication:
```
> set 2fa
```
Disable:
```
> set 2fa dis
```
# Commands:
## `npass`:
Create a new password entry.

Usage:
```
> npass
```
## `edit`:
Edit a password entry.

Usage:
```
> edit <pass_id>
```
## `gent`:
Get a password entry (password is hidden).

Usage:
```
> gent <pass_id>
```
## `gpass`:
Get an entry's password in cleartext.

Usage:
```
> gpass <pass_id>
```
## `dpass`:
Delete a password.

Usage:
```
> dpass <pass_id>
```
## `sche`:
Check all your password's health.

Usage:
```
> sche
```
## `mpass`:
Generate a random password.

Usage:
```
> mpass
```
## `cmast`:
Change `master password`.

Usage:
```
> cmast
```
## `exit`:
Exit the Krypt process.

Usage:
```
> exit
```
## `set`:
Change a Krypt setting.

Usage:
```
> set <setting_name>
```
Settings list:
Name | Commands
-----|---------
2fa|`dis`
## `list`
List all the stored passwords.

Usage:
```
> list
```
## `search`:
Search for a password with a particular name.

Usage:
```
> search <keyword>
```
