This guide will set you up for getting started with Krypt. The steps are divided into sections in a stepwise manner.
# Pre-requisites:
[Node.js](https://nodejs.org/en/download/) is required for Krypt to function.
# Installation:
Clone the repository:
```
$ git clone https://github.com/Mkorp-Official/Krypt.git
```
Change your directory:
```
$ cd krypt
```
Install the script globally:
```
$ npm install --global
```
Set up your database:
```
$ krypt
```

# Basic Krypt:
Krypt contains storage cells called databases. Each database has it's own credentials and data. One computer can contain multiple databases. When storing passwords, you have to do it inside a database.

Commands shown with the `$` sign are run directly from the terminal. Commands shown with the `>` sign are run from a `Krypt process`, that is, after logging in to a database.

## Database Commands:
Create a new Database:
```
$ krypt new
```

Switching Databases:
```
$ krypt switch <database_name>
```

Deleting a database:
```
$ krypt delete <database_name>
```

Listing all the Databases:
```
$ krypt list
```

Once a database is selected, you can enter it using:
```
$ krypt
```

If it is a new database, it will ask for passwords to secure it with. Otherwise, it will ask for your credentials.

## New Database:

![Setting up Krypt](https://github.com/raklaptudirm/Krypt/blob/main/imgs/init.png)

## Old Database:

![Asking for credentials](https://github.com/raklaptudirm/Krypt/blob/main/imgs/login.png)

## Basic Commands:
Create new password:
```
> new
```
Delete a password:
```
> delete <password_id>
```
Edit a password:
```
> edit <password_id>
```
Get a password (censored):
```
> gent <password_id>
```
Get a password (cleartext):
```
gpass <password_id>
```
Help:
```
> help <command>
```

- For a full list of commands, see [here](https://github.com/raklaptudirm/Krypt/wiki/Command-Documentation)
- For a full list of Krypt's features, see [here](https://github.com/raklaptudirm/Krypt/wiki/Features)