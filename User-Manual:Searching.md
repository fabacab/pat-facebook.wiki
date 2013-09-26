This page describes how to use the Predator Alert Tool for Facebook's search interface and how to choose a Facebook user to share information about.

## Searching for information about Facebook users

From the app Dashboard, click on "Search." This will take you to PAT-Facebook's search page. You can use this page to search for information shared with PAT-Facebook about any Facebook user, even users you have blocked or who have blocked you.

### Search for information about a Facebook user

To search for information about a Facebook user, type the user's legal name, Facebook username, or Facebook user ID number into the "I want to know if there is any information about" field. Then click the "Search" button beneath it.

PAT-Facebook recognizes three different types of input for this field:

* A [search query](./User-Manual:Searching#search-by-query), like a legal name.
* A [Facebook username](./User-Manual:Searching#search-by-username), which is the part of the person's Facebook profile URL after `facebook.com/`. For instance, if a user's Facebook profile URL is `https://www.facebook.com/zuck`, then their Facebook username is `zuck`.
* A [Facebook user ID number](.User-Manual:Searching/#search-by-id-number). Some Facebook users don't have a username, but they all have a user ID number. For instance, Facebook founder Mark Zuckerberg's user ID number is `4`, so you can also view his profile by going to [https://www.facebook.com/4](https://www.facebook.com/4).

#### Search by query

The simplest way to find users is to type the name you think they use on Facebook, such as their legal name. [Facebook users can opt-out of being included in these search results by changing their privacy settings](https://www.facebook.com/help/124518907626945), and many do. If the user you are trying to find has chosen to hide themselves from search results, the only way for PAT-Facebook to find these users is by [searching for their username](./User-Manual:Searching#search-by-username) or [searching for their Facebook user ID number](./User-Manual:Searching#search-by-user-id-number). Searching for a user by their Facebook username or ID number is also the only way to find users who you have blocked or who have blocked you.

Many of Facebook's users have the same or similar names. This means that your search query may find many users named, for example, "John Smith," not just the one John Smith you intended to find. However, you can only search for or share information about one user at a time.

If your search finds more than one person, you will need to [tell PAT-Facebook which person you intended](./User-Manual:Searching#disambiguating-users-in-search-results).

#### Search by username

If you already know a person's Facebook username, you can type it in and click the "Search" button. PAT-Facebook will search Facebook for that user, specifically, but it will *also* search Facebook for anyone else who may have a similar name or username. If PAT-Facebook finds any possible matches, it will ask you "Which [person] did you mean?" and show you a list to choose from.

If you don't already know a person's Facebook username, you might be able to find it by [searching for them on Facebook itself](https://www.facebook.com/help/460711197281324). Once you find their profile and load it, examine your Web browser's address or location bar. It will read something like `https://www.facebook.com/zuck`. The part after the `facebook.com/` is their username (`zuck`, in this case). Some people on Facebook don't have a username, only a user ID number. In this case, your Web browser's address bar will read something like `https://www.facebook.com/profile.php?id=4`. The ID number is the part after `id=` (`4`, in this case). You can use a Facebook user ID number as though it were a Facebook username (because usernames are just references to numbers in the same way that you can write "one" to mean 1 in English).

Facebook will never show you users you have blocked or users who have blocked you in its search results, but you can often still find their username by searching for them using a different search engine, like [Google](https://www.google.com/). For example, if you blocked Mark Zuckerberg on Facebook and didn't know his username, you could [ask Google to find his profile for you](https://www.google.com/search?q=site%3Afacebook.com%20mark%20zuckerberg) by googling for `site:facebook.com mark zuckerberg`:

![Screenshot of searching Google for a Facebook profile.](../wiki/images/search-google-for-facebook-profile.png)

In this example, we [use Google's `site:` search operator](http://www.googleguide.com/advanced_operators_reference.html#site) to show us matches for "mark zuckerberg" but only from Facebook.com. Sure enough, Mark Zuckerberg's profile is the first result. His Facebook profile URL, along with his username (`zuck`) is also shown.

#### Search by user ID number

Some people on Facebook don't have a username, only a user ID number, but *all* Facebook users have an ID number. A Facebook user's username and ID number are interchangeable, which means if they *do* have a username, you can use their ID number anywhere you could use their username.

If you already know a person's Facebook user ID number, you can type it in and click the "Search" button. PAT-Facebook will search Facebook for that user, specifically, but it will also search Facebook for anyone else who may be using numbers in their name. If PAT-Facebook finds any possible matches, it will ask you "Which [person] did you mean?" and show you a list to choose from.

If you don't already know a person's Facebook user ID number, you should look for their profile by trying to [find their username](./User-Manual:Searching#search-by-username), instead. Once you find their profile URL, copy it, go to [FindMyFacebookId.com](http://findmyfacebookid.com/), and paste it into the search form there. If the URL you entered was valid, the Find My Facebook ID website will show you the user ID number associated with that profile URL.

#### Notes on searching for users

When searching for users, PAT-Facebook tries its best to find a match even if the text you entered returned no results. It does this by [trying to guess a Facebook user's username based on your input](https://github.com/meitar/pat-facebook/commit/5db6f18f17badd8734fa7ae6f08229b037258709). If you are absolutely sure a profile exists that PAT-Facebook cannot find, please let us know by [filing a bug report](https://github.com/meitar/pat-facebook/#reporting-bugs-and-other-issues).

##### Disambiguating users in search results

If PAT-Facebook finds more than one user based on the text you typed, it will present you with the question, "Which [person] did you mean?" along with a list of some possible matches. Each possible match appears as their current Facebook profile picture, their name (which is also a link to their profile), and if possible, their gender, bio, and birthday to help you find the person you intended. If there are even more possible matches than shown at first, PAT-Facebook offers you a "Show more search results…" button. Click it to load the next batch of results.

If you are searching for someone with a common name, it may take many batches of search results before they appear. Remember, as of this writing, Facebook has over 900 million users. Therefore, if you are having trouble finding someone, we suggest you try [searching for them by their Facebook username](./User-Manual:Searching#search-by-username).