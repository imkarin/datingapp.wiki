To keep our userdata safe, it is important to store their passwords in an appropriate manner. Storing the passwords in database as is, would be very unsafe: if someone gets access to the database, all the passwords would be there for the taking. We want to encrypt these passwords to provide an extra layer of security for our users.

There are several npm packages that help encrypt passwords, and compare passwords to stored hashes in the database when a user tries to login. In this article we'll go through some of the most popular packages.

## bcrypt

## scrypt

## argon2
### argon2i

## Sources
Preziuso, M. (2019, February 16). Password Hashing: PBKDF2, Scrypt, Bcrypt and ARGON2. Retrieved from https://medium.com/@mpreziuso/password-hashing-pbkdf2-scrypt-bcrypt-and-argon2-e25aaf41598e