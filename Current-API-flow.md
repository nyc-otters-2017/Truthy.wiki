The user inputs the URL of the news story they want to be analyzed. 

Server analyzes url host for known fake news site

Watson Alchemy analyzes the keywords, entities, sentiment, doc-emotion, taxonomy, author, title, and body of text. 

The body of text is passed to DatumBox to be analyzed for subjectivity

The keywords and entities are sent to AYLIEN for other relevant news stories

The author and website is sent to Full Contact for credibility analysis

The results are rendered to the page with 
 ** reactified links one each entity and keyword
 ** document analysis
 ** results and rating
