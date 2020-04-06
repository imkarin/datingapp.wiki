To keep our userdata safe, it is important to store their passwords in an appropriate manner. Storing the passwords in database as is, would be very unsafe: if someone gets access to the database, all the passwords would be there for the taking. We want to encrypt these passwords to provide an extra layer of security for our users.

There are several npm packages that help encrypt passwords, and compare passwords to stored hashes in the database when a user tries to login. In this article we'll go through some of the most popular packages.

## Bcrypt and Scrypt
SCrypt and BCrypt are computationally difficult algorithms, designed to store passwords through a one-way hashing function. You put your plain text password into the algorithm, and after some computation, it returns a (more complicated) output. The goal here, is to make it harder for attackers to guess your password: if an attacker only has your password as a hash, he will have to run the algorithm a massive amount of times to be able to convert it to a plain text password. So, the idea behind these algorithms is to increase the time to take a single guess (run the algorythm once), so that finding the actual password will take ages.

BCrypt requires computational power to run this algorithm, while SCrypt relies on high memory requirements.

### Disadvantages
However, there are several disadvantages to these solutions. Running the algorithm isn't only exhaustive for attackers, but also for the server: processing a register/logon event requires extensive computation, taking away from the application's resources. This is not insignificant, especially once your user database starts expanding.

There are more reasons why algorithms like this might not be the best option. There is a function that can calculate the maximal time it will take an attacker to find a password for sure, given certain parameters. These parameters are based on the complexity of the password and the storing method. One of the parameters in this calculation, is the amount of times we iterate our algorithm per run. For example, if the algorithm is built to iterate over itself 1000 per "run" (password check), this quickly increases the amount of time it takes to check a password. But again, this doesn't only go for the attacker: your application must also perform 1000 times more work everytime someone logs on. With a larger user database, all this effort may outweigh the (cost) benefit.

Lastly, the exhaustive nature of algorithms like Bcrypt and Scrypt can actually be used by a clever attacker to bring an application/website offline with ease - by creating a large number of login events. This is why lots of developers choose not to use these algorithms for designs today.

## Argon2
Argon2 has been around for several years and won the Password Hashing Competition in 2015. 

## Sources
Preziuso, M. (2019, February 16). Password Hashing: PBKDF2, Scrypt, Bcrypt and ARGON2. Retrieved from https://medium.com/@mpreziuso/password-hashing-pbkdf2-scrypt-bcrypt-and-argon2-e25aaf41598e

https://blog.benpri.me/blog/2019/01/13/why-you-shouldnt-be-using-bcrypt-and-scrypt/