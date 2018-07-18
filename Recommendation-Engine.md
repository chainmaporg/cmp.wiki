## Short-Term Goals (As soon as categories are in production.)

Use Solr's TF-IDF relevancy capabilities to make suggestions. 
* ### Manually create a list of common keywords (+synonyms) that can be selected as user interests on their profile.
1. Categories can be used as keywords. If categories are insufficient then,
2. Write down a list of keywords to be stored in the mysql database, just whatever seems relevant to each keyword.

* ### Use user interests from their profile to make recommendations that are displayed on their profile from a solr search based on relevancy on each keyword.
1. Query the mysql database for categories and keywords. (In one day after category selection can be used in production).
2. Then conduct searches on solr for each keywords, and randomly select 5 results to display on the user's profile. Results are passed as an array through JSON. (Completed.)
3. Integrate jobs, resources, articles into recommendation engine **(RISK: Requires all relevant materials to be indexed and stored on the solr search engine.)**
4. Use Case: The user can then click on the url of each object in the JSON, as if they searched and clicked on the resource themselves. **(Requires user profile box for recommendations.)**

* ### If no interests are selected, display results from generic selected keywords list.
1. All category options in user profile will make up the list.

## Medium-Term Goals (1-2 weeks after short term)
Use unsupervised methods to cluster keywords.
* Use text rank to learn relations between keywords using a python script in the backend.
* Make suggestions based on keywords related to profile interests.
Use Case: User will see a more broad range of suggestions, reducing chance of seeing the same link and increasing recommendation usage.

## Long-Term Goals (1 week after medium term)
* Integrate into production, automatically schedule calculations as new materials are added, and store the relations into the database.
* Use Case: User will get better (more data and more articles == better results) and more relevant recommendations as new material is added (or else only previously ranked articles will be able to be recommended). Since the process will be automated, the time for the user to benefit from new article recommendations will be scheduled rather than when someone gets around to run the process. **(RISK: Back end engine needs to be able to run python scripts or script must be translated into JS)**

# Generic Recommendations

* User without selected keywords can be given selections based on keyword popularity, stored in mysql db
* top 6 most searched keywords used as generic keywords 
