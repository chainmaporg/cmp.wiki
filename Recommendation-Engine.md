[GZ] 
((
_Good start_
_* but let us go much deeper and let us be specific, what is the time line for each goals._
_* Better to use use case example to tell what customers shall experience from the recommendations._
_* Every term (short, medium and longterm), I expected to be all in production and the end goal is to make people have the "best route" to learn and connect. But how to measure the "best route"? Also for each goal_
))
## Short-Term Goals

Use Solr's TF-IDF relevancy capabilities to make suggestions.
* Manually create a list of common keywords (+synonyms) that can be selected as user interests on their profile.
[GZ] 
((
_Good idea, but let us be specific, we have category defined already. What are these common keywords, how to generate them and keep a list anywhere?_
))

* Use user interests from their profile to make recommendations that are displayed on their profile from a solr search based on relevancy on each keyword.
[GZ]
((
_Be specific, what are the system components which needs to be ready to get the job done?_
))

* If no interests are selected, display results from generic selected keywords list.
[GZ]
((
_Good idea, but what are these generic selected keywords? How to get them?_
))

## Medium-Term Goals
Use unsupervised methods to cluster keywords.
* Use text rank to learn relations between keywords.
* Make suggestions based on keywords related to profile interests.
[GZ]
((
_What would be the difference which can be measured(key metrics) from the short term solution?_
))

## Long-Term Goals
Integrate into production, automatically schedule calculations as new materials are added, and store the relations into the database.
[GZ]
((
_What would be the difference which can be measured(key metrics) from the short term solution?_
))

