## Short-Term Goals
Use Solr's TF-IDF relevancy capabilities to make suggestions.
* Manually create a list of common keywords (+synonyms) that can be selected as user interests on their profile.
* Use user interests from their profile to make recommendations that are displayed on their profile from a solr search based on relevancy on each keyword.
* If no interests are selected, display results from generic selected keywords list.

## Medium-Term Goals
Use unsupervised methods to cluster keywords.
* Create vector representations of documents using solr or using original txt files.
* Use cosine similarity and clustering to learn relations between keywords.
* Make suggestions based on keywords related to profile interests.

## Long-Term Goals
Integrate into production, automatically schedule calculations as new materials are added, and store the relations into the database.