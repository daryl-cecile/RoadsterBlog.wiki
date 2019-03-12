[Home](Home.md) / Get Article

## Getting an article

Once you have created your data models and repositories, you can start getting data from the database.

As part of this library, an Article repository has been created as an example. Using this repo, data from the database is 
returned as an `ArticleModel` instance containing article information.

To do this, simply use `$ServiceProvider->ArticleProvider->get()`, passing in the article id. This will return an **ArticleModel** instance
containing the relevant data for that article.
