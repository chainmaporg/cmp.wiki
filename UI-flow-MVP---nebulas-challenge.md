## UI Sub Feature Flow Details ##
(This page listed all initial ideas, the sub feature links below holds refined details when we work on the feature)

* [SmartContract](https://github.com/lianran/ChainMap_SmartContract)
* [Challenge and Answer](https://github.com/chainmaporg/cmp/wiki/UI--forum--(Question-and-Answers))

No/     Description/                        A.UITrigger/       B.BackendAPI/      C.Database/   D.SmartContract/
1.       Account- User Register
2.       Account- Sign on                                    
3.       Challenge -post
4.       Challenge -Answer
5.       Challenge - Vote
6.       Challenge - Accept
7.       View - View all questions
8.       View - View all answers
9.       View - View all users


## (0) Token incentive in general
* Total tokens is 2 billions, called CMP
* Each account has one wallet
* 1 kodo is the basic reward unit
* kodo and token has a fixed ratio of mapping during a reward window (e.g. 100 kodo -> 1 token for the first session)
* reward trigger - only challenge post and answer get reward which is triggered by the challenge poster accepts the challenge
* Token distribution window - depends on blockchain settings (e.g. 10 mins, shall have fixed tokens to be issued) have community pool tokens and the kodo-to-token mapping is decided at the time when token distribution window start

## (1) Employer or User Sign up form

User Signup form fields:
1. Company (no need for MVP)
2. User First Name
3. User Last Name
4. User name
5. user email
6. user phone no
7. user password for the account
8. payment address
9. check box to know whether user wants to be reviewer or not.

Now if user submits the forms, Then based on user's input data, User account will be created. If user checks the first check box then a company account will also be created.

  **API**: Signup the user object - bool signUp(user) 

[pre-screen] - Home page
[Post-screen] - The profile page

[Token Incentive] - None

#### Smart Contract

No action.

## (9) Developer Profile 

The developer should be able to see his profile in his profile page and see challenges in the challenge boards and when he find one challenge interested and he shall save to his favorites for his late usage or follow up.

[pre-screen] - sign-on form
[after-screen] - Profile

[Token Incentive] - None
**API**: getProfile - user getProfile(accountId) 



## (10) User posts a Challenge

[Working Link](https://github.com/chainmaporg/cmp/wiki/UI--forum--(Question-and-Answers))

[pre-screen] - Challenge board
[after-screen] - Challenge board

[Token Incentive] - None

**API**: Post the job- bool postChallenge(accountId, challenge, challegeLevel, challegeType) 

	The DB should generate a challenge id for every challenge.
	The level of difficulty should be set by challenge poster.
	The category of challenge is set by challenge poster.
        The time estimation is set by the challenge poster.

#### Smart Contract

- name: PostChallenge
- parameters: challengeId,  challengeLevel,  challenge, timeEstimation
- return: null

## (11) Any user answer the posted challenge

[Working link](https://github.com/chainmaporg/cmp/wiki/UI--forum--(Question-and-Answers))

[pre-screen] - Challenge Page
[after-screen] - Challenge Page

[Token Incentive] - Yes
**API**: Answer the challenge - bool answerChallenge(accountId, challengeId, answer) 

	The DB should generate an answerId for every answer.

#### Smart Contract
- name: AnswerChallenge
- parameters:challengeId, answerId, answer (? should we add other parameters such as category)

	The token incentive is based on 1. category; 2. difficulty level; 3. the votes; 4. timeestimation.
	So the reward will been set after the challenge poster accept the answer is OK now. The most voted answer is the winner. 
         


- return: null  

## (12) Community users vote the answer of the posted challenge

A. When developer goes to the challenge board, he can see the challenges sorted by the datetime

  **API**: Get all challenges and return a sorted list of challenge objects- [] getChallenges(void) 

  **Flow**: UI->Service->MySQL (Table of challenge)

####Smart Contract
- name: GetChallenge
- parameters: challengeId
- return: challengeInfo

B. If he clicks on that specific challenges he will be redirected to the challenge details pages with multiple answers available to see. And for any answer, there will be two button, 'Like', 'Dislike'. Use one simple window is fine so the person can see all in one window.

#### Smart Contract
- name: VoteAnswer
- parameters: answerId,result(like:1,dislike:-1)
- return: null

Note: A developer can give the answer of his own challenge but wait for for next day and also can not vote of his own challenge.

  **API**: Get all sorted answers (by datetime) for the challenges- [] getAnswer(challengeId)

  **Flow**: UI->Service->MySQL (Table of Answer)
####Smart Contract
- name: GetAnswer
- parameters: answerId
- Return: answerInfo

[pre-screen] - Challenge Page
[after-screen] - Challenge Page

[Token Incentive] - Rewarded entities (answer)

  **API**: post the vote for that answer - bool vote(answerId, choice)

  **Flow**: UI->Service->MySQL (Table of Vote)

## (13) Top ranked developers report

We should be able show a report with top ranked developer(at GMT 00:00 time each day). 

[pre-screen] - menu items called "ranking"
[after-screen] - ranking page

[Token Incentive] - Yes (for top 5% developers/employers)

**API**: getRankedDevelopers within the scope of the category- [] getRankedDevelopers(category) 



## Reference Sites:

https://bountyone.io/

https://gitcoin.co/
