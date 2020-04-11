# External API
We want the user to see people with matching movie interests. So a user has to be able to add movies they like to their profile. We want these movies to show on their profile pages with a title, image and description about the movie. This can be done with fetching data from an external database/API.

## IMDb Search Suggestions
### About IMDB

IMDb is the world's most popular source for movies, TV series, actors and celebrities. Their database includes millions of movies, TV series and entertainment programs.

### Their API
IMDb has an official API called _Search Suggestions_. Unfortunately, it is **undocumented**. The API has a JSON-P format and the callback parameter cannot be customized, so you cannot really implement your own requirements.

IMDb also did distribute data in text files at [http://www.imdb.com/interfaces](http://www.imdb.com/interfaces).

### Why not?
Because it is undocumented we chose to not use it. If we did, we had to look everything up and combine codes pieces from other people/projects and that will make the syntax of our code much much worse.


## TMDb - The Movie Database API
### About TMDb

This API is a community build movie and TV database. They started in 2008 and since then everything has been added by the community.

### Their API
To use the Movie Database API you have to use the [npm package request](https://www.npmjs.com/package/request) to make HTTPS calls. After you signed up for an account you can apply for the _API key_, here you have to explain what your purpose is for using the API. After that you receive your unique API key. You have to put this key in the HTTPS request. Like this:

`https://api.themoviedb.org/3/movie/76341?api_key=<<api_key>>`

With the npm request package you can simply request any movie, TV and actors. Like this:

`request(https://api.themoviedb.org/3/movie/76341?api_key=<<api_key>>)`

### Why?
We chose this API because the [documentation](https://developers.themoviedb.org/) is very elaborate. The data has many many details, this gives us a lot of freedom and a wide range of data to choose from.
They also offer high-resolution posters and their poster database gets updated every day.
It's a widely used API, so that gives us the trust and the certainty that it is legit.

## OMDb - The Open Movie Database API

### Sources:
[https://rapidapi.com/blog/how-to-use-imdb-api/](https://rapidapi.com/blog/how-to-use-imdb-api/)

[https://stackoverflow.com/questions/1966503/does-imdb-provide-an-api](https://stackoverflow.com/questions/1966503/does-imdb-provide-an-api)

[https://help.imdb.com/article/imdb/general-information/what-is-imdb/G836CY29Z4SGNMK5?ref_=__seemr#](https://help.imdb.com/article/imdb/general-information/what-is-imdb/G836CY29Z4SGNMK5?ref_=__seemr#)
