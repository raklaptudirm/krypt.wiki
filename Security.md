Passwords are very important in today's world therefore effective management of passwords is also necessary. Krypt, seeing this importance of passwords, keeps them as safe as they can be, following all the major security protocols. In this article, I will discuss how Krypt keeps your passwords safe.

# 1. Master Password:
Krypt has a `master password`, a password that only you, the user are supposed to know. This password forms the basis of all security measures taken by Krypt. Since I can't change user habits, I'll assume you have kept your `master key` safe. Falling on someone else's hands, it could be used to access all your passwords.

Now, Krypt needs a way to verify your password input. But storing it in a database is not an option, as it can be easily retrieved just by opening the database file. For this purpose, Krypt uses the SHA-256 hash algorithm to store your password. If you don't know, Hash algorithms are functions which are easy to do one way, but hard to reverse.

For example:
```
if f(x) = y
and if you know y
You still can't find x
```
SHA-256 gives you [*256-bit security*](https://www.youtube.com/watch?v=S9JGmA5_unY), or it takes on average about `2^256` guesses to guess the original message.

Krypt hashes your password twice to create the `checksum` and once for the `key`
```js
checksum = SHA_256(SHA_256(password))
key = SHA_256(password)
```
The checksum is stored in the database, but the key is recreated at the start of every session. Therefore, to validate your input, Krypt simply hashes the input twice and then compares them, and if they are the same, gives login and generates the key:
```js
input_hash = SHA_256(SHA_256(input))
if (input_hash === checksum) {
  login()
  key = SHA_256(input)
} else {
  error()
}
```
# 2. Password Encryption:
Remember the `key` which we generate on login? It is time to use it.

For encrypting passwords, Krypt uses the NIST standard [AES or Rijndael Encryption Algorithm](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard). It is a world-class algorithm and deemed suitable for protecting U.S. Government's `Top-secret` level information.

The algorithm requires 3 inputs: `text`, [`iv`](https://en.wikipedia.org/wiki/Initialization_vector) and `key`.

The `text` is the plaintext that is to be encrypted.

The `iv` or initialization vector defines the starting values of the algorithm to generate different outputs for the same text. It should be random and public.

The `key` is the secret password used to encrypt the `text`. This is the `key` that we generated.

On login, Krypt carries out 2 tasks:
- Load Database: Loads the database file with the settings, checksum, and ciphertext.
- Load Passwords: Decrypt the loaded ciphertext.

On any changes to the database, Krypt re-encrypts the database and reloads them.
# 3. Password Health checking:
Users are sometimes lazy and give their accounts easy passwords like `123456`, `qwerty`, `abcde`, etc which can be broken easily with a [dictionary attack](https://en.wikipedia.org/wiki/Dictionary_attack). Krypt provides an in-built password generator to generate strong passwords and a password health checker.

The Password heath checking has two parts:
- Strength check: Krypt uses an inbuilt algorithm to check how easily a password can be broken and rates it as `WEAK`, `MEDIUM`, or `STRONG`.
- Leak check: Krypt uses the [Have I Been Pwned](https://haveibeenpwned.com/Passwords) service to check if your password has been leaked.

The security check can be performed by the `sche` command after login:
```
$ krypt
PASSWORD: ***********
Logged in.

> sche
```
This automatically performs Health checks for every password and prints out the weak or leaked ones.
# 4. Implementation:
Another important aspect of security is the *implementation* of the algorithms. However secure the method, bad implementation can lead to an oversight which could expose weaknesses and could be a victim of attacks that takes advantage of a bad implementation of an algorithm.

Keeping this in mind, Krypt uses the `cryto` module of `node.js` for the algorithms, while the `Encrypt.js` file contains wrapper functions for the easy use of the algorithms.
# Conslusion:
So, here is why `Krypt` is so secure:
- It follows all security protocols to keep your data safe.
- No one except you knows the master password, not even Krypt.
