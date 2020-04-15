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
Like BCrypt, Argon2 is an adaptive one-way function that hashes plain text passwords. Adaptive meaning that developers can control the "work factor" of the algorithm: you can tune it so that it'll take the most amount of effort to complete, without negatively affecting the user's experience. Argon2 has been around for several years and won the Password Hashing Contest in 2015.

One of the primary gains of Argon2 over BCrypt, is due to the addition of memory requirements (like SCrypt). Argon2 algorithms require lots of memory to be executed, as oppose to BCrypt that relies on computational power. However, hardware that incorporates large amounts of memory (FPGAs and ASICs), are very expensive: so you're basically forcing an attacker to pay a significantly large amount of money in order to run your algorithm.

For this reason and several others, many developers nowadays advise the use of Argon2 in new applications. There are many resources out there that make it very simple to get started with Argon2: not only the clear npm documentation, but also tutorials and articles explaining how to choose the right parameters for the algorithm.

## Our choice
We've decided to use Argon2 to hash our user passwords. Since we focus on a pleasant user experience and our application is based on NodeJS, which is known for its fast runtime, the advantages of Argon2 suit our goals well:

* Argon2 gives us the option to adapt its parameters easily, tuning it in a way that will make it hard for attackers to find passwords, but not too exhaustive for our application to process login events. This is important, as a fast and pleasant user experience plays a big role in our dating app.
* Argon2 is quickly gaining popularity and is becoming more and more widely used. Despite it being fairly young, it won the Password Hashing Contest in 2015. As we are only beginners, this plays a big role for us. By using an algorithm that is well-known and proven to be effective, we encounter the least possible amount of problems. If we do run into errors, there will be lots of resources available for us to troubleshoot and fix.

### Implementation in our code
First, we use Argon2 to hash a password that's given on registration. The hashed password gets saved in the new user object, in the database. We've chosen to use Argon2's standard, recommended parameters for computational cost: `t = 3` for iteration, `p = 1` for parallelism and `m = 4096`. This provides a decent balance between the time it costs to handle the password hashing, and the strength of its security.

You can see this in the server file: [index.js, line #319](https://github.com/KarinMeijvogel/datingapp/blob/master/index.js#L319).

![argon2-2](https://user-images.githubusercontent.com/57796369/79152334-4d2fcc80-7dcc-11ea-85b0-c4b85e934308.PNG)

On the login page, we use Argon2 to validate the user: if the given e-mail exists in the database, Argon2 compares the given (plain text) password from the request, to the hashed password in the database.

You can see this in the server file: [index.js, line #140](https://github.com/KarinMeijvogel/datingapp/blob/master/index.js#L140).

![argon2-1](https://user-images.githubusercontent.com/57796369/79152332-4bfe9f80-7dcc-11ea-8965-2c601cbb31ce.PNG)


## Sources
L. (2019, January 13). Why You Shouldn’t be Using BCrypt and Scrypt – Ben Prime. Retrieved from https://blog.benpri.me/blog/2019/01/13/why-you-shouldnt-be-using-bcrypt-and-scrypt/

Preziuso, M. (2019, February 16). Password Hashing: PBKDF2, Scrypt, Bcrypt and ARGON2. Retrieved from https://medium.com/@mpreziuso/password-hashing-pbkdf2-scrypt-bcrypt-and-argon2-e25aaf41598e

Z. (n.d.). bcrypt vs scrypt vs argon2 · zaiste.net. Retrieved April 5, 2020, from https://zaiste.net/security/vs/bcrypt-scrypt-argon2/
