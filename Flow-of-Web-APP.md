* user enters URL into search bar --> post '/analyze'

* our route controller need to do the following:

- Watson API will grab Title, body, sentiment information, etc (JJ please feel free to add to this) Okay -JJ
    - Watson Alchemy analyzes the keywords, entities, sentiment, doc-emotion, taxonomy, author, title, and body of text.
    - The body of text is passed to DatumBox to be analyzed for subjectivity

    - The keywords and entities are sent to AYLIEN for other relevant news stories

- the URL string will be checked against our blacklist, based on conditions will let user know if the source(domain) of this article is flagged or not.

- FULL contact API, if author name is found by Watson API, fetch author_info. Otherwise, let user know that no author was found... this is a potential flag, if author is found on website, user is free to look up the author.
