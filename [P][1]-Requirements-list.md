In this dating app, people can find and match with each other based on shared movie interests. In order to create a pleasant user experience, there are several features that need to be implemented into the app.

## Requirements
### Must have
* ✔️  `Jelmer` Registration page 
* ✔️ `Karin` Login page 
* 🔲 `Jelmer` User profile page that can be edited (name, age, photo, movies)
* ✔️ `Karin` Like and dislike functionality
* ✔️ `Karin` Liked page 

### Should have
* 🔲 `Jelmer` Display people based on shared movies
* ✔️ `Karin` Gender filter
* ✔️ `Karin` Age filter

### Could have
* ✔️ `Karin` "Pending" section on the liked page
* 🔲 `Maarten` Location filter
* _Notification when the user has a new match_
* _Chats with matches_

### Would have
* _(Dis)liking people by swiping_
* _Liking people by doubletapping_

## Feature branches
We will work on these features through in separate GitHub branches. These will be:

### feature/register `Jelmer`
We'll work on the **registration** functionality here.

### feature/login `Karin`
We'll work on the **login** functionality here.

### feature/profile `Jelmer`
We'll work on the functionality to **update** the profile here: name, age, photo, movies(filter).

### feature/genderagefilter `Karin`
We'll work on the functionality to **update** the gender and age filters here, and display content (people) accordingly.

### feature/distancefilter `Maarten`
We'll work on the functionality to **update** the distance filter here, and display content (people) accordingly.

### feature/matching `Karin` 
We'll work on the functionality to **like** people here, and match them when they're in each others "hasLiked" arrays.