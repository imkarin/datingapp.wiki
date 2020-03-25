## Discord server
![w1discord](https://user-images.githubusercontent.com/57796369/77199914-e8919280-6ae9-11ea-9ff0-0916a57a15b7.PNG)

After some testing out with Slack and Discord, we decided to make use of Discord's text and (video)call functionalities. Discord offers a wide range of free functionalities, like:

* Unlimited texting
* Videocalling and screensharing
* File sharing (up to 8MB)

We set up our Discord server and created multiple channels: a general channel, one for each feature and one for bugs. The first message in the general channel consists of useful instructions and points to the repository and wiki.

## Set up the repository and wiki
Set up the homepage of the wiki and created categories for our documentation. Also created the repository with branches: `master`, `feature/matching`, `feature/profile`, `feature/distancefilter` and `fix` (for bugs).

## Set up a Trello board
To plan and keep track of our tasks, we set up a Trello board. We divided the task process in four steps:
1. To do
2. In progress
3. Waiting for team review
4. Done

Tasks can be labeled with "GitHub repository", "frontend", "backend" and "GitHub wiki". Here's how it looked in week one:

![w1trello](https://i.imgur.com/IjEJhSA.png)

## Set up the database
We set up a new database with one collection for all users. Data stored per user:
* UserID
* Name
* Age
* Gender
* Preferred genders
* Description
* Movies
* Location
* HasLiked (array with liked people)
* HasDisliked (array with disliked/removed people)
* Messages (with every match)
![w1databasesketch](https://cdn.discordapp.com/attachments/690581664367247393/692374684230090824/w1database-setup.png)

This is how the database looked after week 1:

![w1database](https://im3.ezgif.com/tmp/ezgif-3-6f772c9fda40.gif)