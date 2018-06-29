## MVP feature
[MVP feature](https://github.com/chainmaporg/cmp/wiki/UI-flow-MVP---nebulas-challenge)

## UI Sub Feature Flow Details ##
(This page listed all initial ideas, the sub feature links below holds refined details when we work on the feature)

* [Challenge and Answer](https://github.com/chainmaporg/cmp/wiki/UI--forum--(Question-and-Answers))

## (0) Token incentive in general
* Total tokens is 100 millions, called CMAP
* Each account has one wallet
* 1 kodo is the basic reward unit
* kodo and token has a fixed ratio of mapping during a reward window (e.g. 100 kodo -> 1 token for the first session)
* reward trigger - only challenge post and answer get reward which is triggered by the challenge poster accepts the challenge
* Token distribution window - depends on blockchain settings (e.g. 10 mins, shall have fixed tokens to be issued) have community pool tokens and the kodo-to-token mapping is decided at the window end

## (1) Employer or User Sign up form

User Signup form fields:

1. Select Company.  (drop down to select a company)
  (there will also be check box to know whether user want to create a company or not. if user checks that, that means user wants to create a company rather then selecting company from the drop down.Then some more form fields will appear:

* Company Name
* Company information
* Company Email
* Company phone no
* Company website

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

## (2) Job Posting form
After sign up, user will login to his system. If user wants to post a job, then he will click the button 'Post a job'. Then a form will appear, where he will be needed to fill up the following fields to post a job.

1. Job description
2. Job location
3. Job qualifications
4. Job length
5. A checkbox to decide whether this job required any reviewer or not.
6. Job summary: the short version of description.

After pressing the submit button Job will be saved in database and posted to the job board. After that, the view shall be switched to job board view with the latest post details (like what developer would see).

	The database should generate a job id for every posted job.

[pre-screen] - The menu with "post job" option
[Post-screen] - Job board

[Token Incentive] - None

**API**: Post the job object - bool postJob(job) 

##### Suggestions

Use IPFS to store the data and record the hash of the data in blockchain maybe.

#### Smart Contract

* Name: PostJob
* Parameters: (jobId, 6, 2, 3, 4)
* Return: Null

## (3) Job Board
Now if any other developer goes to the job board he can see the list of jobs (sortable by fields). And from that job posting, developer will try to contact with the employer to get the job. 

[pre-screen] - The menu with "job board" option
[after-screen] - same

[Token Incentive] - None

**API**: get all jobs which is available for the user - bool getJobsSortedByDates(accountId) 

#### Smart Contract

We provide a function to query job information from JobId. 

* name: GetJobInfo
* Parameters: jobId
* Return: jobInfo



## (4) Job Apply

If a developer desire to complete a posted job, he can apply this job. Developer will press the 'Apply' botton to send an application request.

#### Smart Contract

- name: ApplyJob
- Parameters: jobId
- Return:Null

## (5) Employer assign a job
Based on their internal communication, Employer will award the job to a developer. 
To do that, Employer will go that job posting, and there will be developer list, from where he will select a developer and press the 'Assign a Job'. Then in the system, a job history will be created and job status will be changed to ' Employer assign a job'.

[pre-screen] - profile page
[after-screen] - profile page
[Token Incentive] - Yes

**API**: get all jobs which is available for the user - bool assignJob(accountId, jobId) 

#### Smart Contract

* name:AssignJob
* parameters: jobId, pubKey
* Return: Null


## (6) Job Start
Now the developer will get a notification based on that action where the developer need to accept the job offer. If he press the 'Accept button' then the job status will be changed to "Developer Starts job". That time a button will be visible to the developer which is 'End Task'

[pre-screen] - profile page
[after-screen] - profile page

[Token Incentive] - Yes

**API**: startJob - bool startJob(accountId, jobId) 

#### Smart Contract

* name:StartJob
* parameters: jobId
* Return: Null


## (7) Job end (optional flow)
Developer will complete the project and send that to the employer internally and press the button 'End Task' in the system. Then the job status will be changed to "Developer Stops Job"

[pre-screen] - profile page
[after-screen] - profile page

[Token Incentive] - Yes

**API**: completeJob - bool completeJob(accountId, jobId) 

#### Smart Contract

- name:SubmitJob
- parameters: jobId
- Return: Null

## (8) Job Accept 

After the developer completes a job and submits it, employer can evaluate the submition. If  everything is fine, employer should press the 'Accept' button and accept the job to finish the lifecycle of a job.

#### Smart Contract

- name:AcceptJob
- parameters: jobId
- Return: Null

## (9) Developer Profile 

The developer should be able to see his profile in his profile page and see Jobs in the Job boards and when he find one job interested and he shall save to his favorites for his late usage or follow up.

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
- parameters: address, challengeId,  challengeLevel,  challenge, timeEstimation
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
- parameters:address, challengeId, answerId, answer


	The token incentive is based on category and difficulty level and also the votes and the timeestimation.
	So the reward will been set after the challenge poster accept the answer is OK now. The most voted answer is the winner. 


- return: null  

## (12) Community users vote the answer of the posted challenge

A. When developer goes to the challenge board, he can see the challenges sorted by the datetime

  **API**: Get all challenges and return a sorted list of challenge objects- [] getChallenges(void) 

  **Flow**: UI->Service->MySQL (Table of challenge)

#### Smart Contract
- name: GetChallenge
- parameters: challengeId
- return: challengeInfo

B. If he clicks on that specific challenges he will be redirected to the challenge details pages with multiple answers available to see. And for any answer, there will be two button, 'Like', 'Dislike'. Use one simple window is fine so the person can see all in one window.

#### Smart Contract
- name: VoteAnswer
- Parameters: address, answerId,result(like:1,dislike:-1)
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

## (13) Top ranked developers, employer report

We should be able show a report with top ranked employer and developer(at GMT 00:00 time each day). We highlight the trend of the ranking (daily).

[pre-screen] - menu items called "ranking"
[after-screen] - ranking page

[Token Incentive] - Yes (for top 5% developers/employers)

**API**: getRankedDevelopers within the scope of the category- [] getRankedDevelopers(category) 

**API**: getRankedEmployers within the scope of the category- [] getRankedEmployers(category) 

## (14) Employer un-post a job

The job is not available.

[pre-screen] - Profile
[after-screen] - Profile

[Token Incentive] - None

**API**: unPostJob for the existing job which means the job is not available- [] unPostJob(accountId, jobId) 

#### Smart Contract

- name:UnpostJob
- parameters: jobId
- Return: Null



## (15) After voting window pass, we reward the best answer with most positive votes ([likes]-[dislikes]) and popular votes.

[Token Incentive] - Rewarded entities (the user posting the popular answer and the voters with popular answer)

  **API**: bool rewardAnswer(accountId, txId);bool rewardVoter(accountId,txId)

  **Flow**: Backend trigger during the reward time.
#### Smart Contract
- name: RewardAnswer
- parameter: answerId
- return: null


## (16) Hottest Job posting and challenge

We should be able show a report with top ranked job posting and developer(at GMT 00:00 time each day). We highlight the trend of the ranking (daily).

[pre-screen] - Job ranking Page
[after-screen] - Job ranking Page

[Token Incentive] - Yes


**API**: getHottestJobs sorted by hotness - [] getHottestJobs() 

**API**: getHottestChallenges sorted by hotness - [] getHottestChallenges() 


## Reference Sites:

https://bountyone.io/

https://gitcoin.co/