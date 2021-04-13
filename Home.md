![Krypt](https://github.com/raklaptudirm/Krypt/blob/main/imgs/logo.png)

Krypt is a secure, versatile, fast. and feature-rich password manager which can be run from your terminal. It applies the latest [security protocols](https://github.com/raklaptudirm/Krypt/wiki/Security) to keep your passwords secure. Installing is as easy as cloning the repo and installing the script globally.
# Why Krypt?
A big question that will come to everyone's mind is that why on earth should they use Krypt out of all the options available out there. The question is of course very natural and will be answered in the following. A full list of Krypt's features can be found [here](https://github.com/raklaptudirm/Krypt/wiki/Features).

## 1. Security:
Krypt uses the state-of-art `AES-256` algorithm for encrypting all the user data. When 2-Factor Authentication is enabled, this encryption is repeated twice.

Krypt uses the `PBKDF-2` function with the `SHA-256` Hash algorithm to generate Encryption keys for `AES`. Krypt uses 500000 (Five hundred thousand) iterations of `PBKDF-2` along with a random salt for key derivation. This makes each key derivation function cost 0.5 seconds (a reason why Krypt seems slow while logging in). This proves to be very costly for the attacker and he/she has hardly any chance of breaking your key. For comparison, 1Password, one of the leading password managers of the age, uses only 100000 iterations of `PBKDF-2`, 5 times less than Krypt.

Krypt's security standard makes sure that only people with the master password and, if enabled, the 2nd factor, can only access the passwords. This is why if you forget your password or second factor, there is no "Forgot password" option because Krypt has no idea how to retrieve your passwords without the master password. So, give a master password that you can remember, cause if you forget it, there is no going back. This may be considered as a weak point of Krypt, but actually, it enables only the people with the master password to be able to access the data and also does not inject any unnecessary security flaw.
## Features:
![Security check with Krypt](https://github.com/raklaptudirm/Krypt/blob/main/imgs/security.png)

Krypt has been filled with all the features you will expect and need from a good password manager. Here is a comprehensive list:
1. Password storage
2. 2-Factor Authentication
3. Password strength checker
4. 2 types of password generators
5. Password leak checking
6. File archive
7. Secure notes with color formatting
8. Multiple databases
9. Complete database security check, along with the strength of stored passwords
10. Master password hint
11. Copy password directly into clipboard without revealing it on-screen
# Start using Krypt:
If Krypt's features seem useful to you, and you want to start using it, Krypt has a very well documented [get-started](https://github.com/raklaptudirm/Krypt/wiki/Get-Started) guide. Go there to get introduced to the password manager.