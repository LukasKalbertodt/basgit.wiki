The idea is similar to GitHub, but to manage different kinds of information and (more importantly) *present* it in a nice and easy to understand manner. 

## A few main concepts

There are users; each user can own multiple so called *buckets* (GitHub equivalent: repositories). However, I'd say our buckets are smaller than typical GH-repos: each bucket contains only one item of a kind, e.g. one recipe. Thus, each bucket is associated with one *item kind*, e.g. 'recipe', which specifies the format in which the item is stored. Each item is stored using one or more text files in a git repository (called *backing files*); for example, a recipe could be stored in a single `.toml` file. In a way, the *item kind* is a serializer/deserializer and, if you prefer to think in that way, similar to the "model" part of MVC.

To display an item, we need another module called a *facade*. Each facade has the ability to render items of one kind. For example, a `RecipeFacade` is able to render recipes. In practice, we will probably have exactly as many facades as we have item kinds: one facade per item kind. But splitting the functionality into two parts is more flexible and maybe easier to think about. 

The facade's task is not just to display the item, but also to offer ways to interact (including *editing*) the item. In the recipe example, we would want to have an editor to easily write recipes without knowing anything about the underlying `.toml` format. Additionally, it would be nice to just press a button "cook now" and the web app would guide you through the cooking process step by step. If you want, you could compare a *facade* to the "view" component of MVC.


## More examples

**Item kinds**:
- List of songs/movies/games: the backing file would only contain basic information, such as the title and year, of a movie or song. The facade would be responsible to display it nicely, e.g. by scraping additional information and finding the cover.
- Text: simple text (maybe markdown, maybe a bit more powerful) with a nice editor offered by the facade.
- Shopping lists: a list of products with links to Amazon, Ebay, etc. The facade will automatically fetch updated prices and possibly does a bunch of other stuff as well.
- ...

**and** (this is an interesting part):
- list of buckets: here we store the link to other buckets with additional meta data, like rating. This enables users to create a list of "my favorite recipes" or "songs, movies and recipes for Christmas".


## Implementation

Each bucket stores its backing files using a git repository. Git might seem absolutely overpowered, but I like the idea of exploring how a web app could use git's capabilities to offer more features to the user. Obviously, the versioning aspect of git can be very handy to the users, but I guess there is much more to explore.

Item kinds and facades both contain some kind of server code, so we can't simply let users specify new ones. In the beginning, it's probably more than sufficient to include the code for those in the server code directly. Later, they can be separated from the main code by dynamically loading them as plugins. 