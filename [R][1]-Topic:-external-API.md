# External API
We want the user to see people with matching movie interests. So a user has to be able to add movies they like to their profile. We want these movies to show on their profile pages with a title, image and description about the movie. This can be done with fetching data from an external database/API.

## IMDb Search Suggestions
### About IMDB

IMDb is the world's most popular source for movies, TV series, actors and celebrities. Their database includes millions of movies, TV series and entertainment programs.

### Their API
IMDb has an official API called _Search Suggestions_. Unfortunately, it is **undocumented**. The API has a JSON-P format and the callback parameter cannot be customized, so you cannot really implement your own requirements.

IMDb also did distribute data in text files at [http://www.imdb.com/interfaces](http://www.imdb.com/interfaces).

### Why not?
Because it is undocumented we chose to not use it, if we did we had to look everything up and combine codes pieces from other people/projects and that will make the syntax of our code much much worse.


### Sources:
[https://rapidapi.com/blog/how-to-use-imdb-api/](https://rapidapi.com/blog/how-to-use-imdb-api/)
[https://stackoverflow.com/questions/1966503/does-imdb-provide-an-api](https://stackoverflow.com/questions/1966503/does-imdb-provide-an-api)
[https://help.imdb.com/article/imdb/general-information/what-is-imdb/G836CY29Z4SGNMK5?ref_=__seemr#](https://help.imdb.com/article/imdb/general-information/what-is-imdb/G836CY29Z4SGNMK5?ref_=__seemr#)