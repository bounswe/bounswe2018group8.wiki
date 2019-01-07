# Test Case ID:SIGN UP
**Title:** Registration

**Test Priority:** High

**Test Scenario:** A guest user wants to sign up as a free lancer or a client.

**Test Purpose:** To test if registration mechanism and remembering registered user mechanism works perfectly.

**Designed by:** Abdullah Coşkun

**Design date:** 30/03/18

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.2.2.1 Signing Up

**Preconditions:** 
1. User is not logged in.
1. Password should be longer than 8 character and contains at least one number one special character.
1. Email should be valid.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Guest User opens Sign Up page||Sign up page will appear||
2|Guest User types email |"mehmet_yigit@gmail.com"|valid||
3|Guest User types password|5801a.38|valid||
4|Guest User clicks sign up||Registration is completed||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Guest User opens Sign Up page||Sign up page will appear||
2|Guest User types email |"mehmet_yigit"|not valid||
3|Guest User types password|588|not valid||
4|Guest User clicks sign up||"Registration is not completed please check if your email and password is valid"||

# Test Case ID:Creation of Job
**Title:** Job Creation

**Test Priority:** High

**Test Scenario:** A Client wants to create a job.

**Test Purpose:** To test if creation of job mechanism works perfectly.

**Designed by:** Abdullah Coşkun

**Design date:** 30/03/18

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.1.2 , 1.2.1.1

**Preconditions:** 
1. Client is logged in.
1. Job creation page is opened.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Client opens job creation page||Job creation page will appear||
2|Client enters description |"I need a website where I can sell my jewellery ..."|valid||
3|Client enters qualifications |"Web designing, Html ..."|valid||
4|Client clicks create ||"Job Creation is completed click here to see freelancers who bids on this project"||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Client opens job creation page||Job creation page will appear||
2|Client enters description |" "|not valid||
3|Client enters qualifications |"jsva Asembly"|not valid because of mistype||
4|Client clicks create ||"Job Creation is not completed please check description and qualification part"||

# Test Case ID:BIDDING
**Test Priority:** High

**Test Scenario:** Freelancer wants to bid for a project that is opened by a client.

**Test Purpose:** To test if bidding mechanism works perfectly.

**Designed by:** A.Selim Karaduman

**Design date:** 30/03/18

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.1.3

**Preconditions:** 
1. User is logged in.
1. User has switched to the Freelancer Mode.
1. The client has opened the project for bidding

## Table
Steps  | Steps of Testing   |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer clicks "Bid For the Project" button||Bidding page will appear||
2|Freelancer gives his/her plan to complete the work|"Hello I am X and i can finish this project on time because..."|||
3|Freelancer clicks "Send" button||The bidding page is sent to the Client||

#   
# Test Case ID:INTERACTION
**Test Priority:** High

**Test Scenario:** Freelancer and client interacts with each other.

**Test Purpose:** To test if interaction mechanism works perfectly.

**Designed by:** A.Selim Karaduman

**Design date:** 31/03/18

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.1.4

**Preconditions:** 
1. Freelancer or Client is logged in.
1. Client has at least one job that freelancer is currently working on. 

## Table
Steps  | Steps of Testing   |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer presses the Interact button on the Client's page|(The Interaction has not been started before)|A chat page appears||
2|Freelancer sends a text message|"Hello ! "|The text message is received on the Client's end||
3|Freelancer sends a file|file.fl (<=25 MB)|The file is received on the Client's end||
4|Freelancer sends a file|file.fl (>25 MB)|Error is given to the freelancer due to the big size of the file||
5|Client presses the Interact button on the Freelancer's page|(The Interaction has not been started before)|A chat page appears||
6|Client sends a text message|"Hello ! "|The text message is received on the Freelancer's end||
7|Client sends a file|file.fl (<=25 MB)|The file is received on the Freelancer's end||
8|Client sends a file|file.fl (>25 MB)|Error is given to the Client due to the big size of the file||

# Test Case ID:SEARCHJOB

**Test Priority:** High

**Test Scenario:** A freelancer wants to search for a job.

**Test Purpose:** To test if searching engine works correctly for both semantic search and filtered search.

**Designed by:** Kübra Eryılmaz

**Design date:** 1/04/18

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.1.1.1 Semantic Search, 1.1.1.2 Filtered Search, 1.1.7.3, 1.2.1.5.1, 1.2.1.5.2 

**Preconditions:** 
1. User is logged in.
1. User has switched to the Freelancer Mode.
1. The freelancer has opened searching page.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer opens Search page||Search page will appear||
2|Freelancer types some tags |"machinelearning", "Android"|Semantic tagging recommends some related tags like "datascience", "deeplearning" , "mobile" ||
3|Freelancer clicks recommended tags|| Semantic tagging recommends some other related tags "ai", "machine", "learning" ||
4|Freelancer clicks search button||Jobs which tagged with "machinelearning", "Android", "datascience", "deeplearning", "mobile" shows up sorted by users past interests||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer opens Search page||Search page will appear||
2|Freelancer choose some filters |deadline<23 Apr, price between 100$- 1000$|||
3|Freelancer clicks search button||Jobs which holds filtering conditions shows up sorted by users past interests||

# Test Case ID:SEARCHFREELANCER

**Test Priority:** Medium

**Test Scenario:** A client wants to search for a freelancer.

**Test Purpose:** To test if searching engine works correctly for filtered search.

**Designed by:** Kübra Eryılmaz

**Design date:** 1/04/18

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.1.1.2 Filtered Search, 1.1.7.2, 1.2.1.5.2 

**Preconditions:** 
1. User is logged in.
1. User has switched to the Client Mode.
1. The client has opened searching page.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Client opens Search page||Search page will appear||
2|Client writes a name |"Mr. Robot"|"there is no such user"|
3|Client writes another name|"Elliot Alderson"|Link to all Elliot Aldersons' page||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Client opens Search page||Search page will appear||
2|Client choose some filters |rate between 6-10|||
3|Client clicks search button||Freelancers which holds filtering conditions shows up sorted by users past interaction||

# Test Case ID:Completion of Job
**Title:** Completion of Job

**Test Priority:** Medium

**Test Scenario:** Both users want to give a feedback.

**Test Purpose:** To test if delivery of project and giving feedback mechanism works perfectly.

**Designed by:** İsmet Dağlı

**Design date:** 02/04/2018

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.2.1.3.1 Rating, 1.2.1.3.2 Comment

**Preconditions:** 
1. Two registered user is logged in, one freelancer mode and one client mode.
1. A formerly created project.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer sets the status of project as finished|| Job is done ||
2|Client gets the status of project when having enough money|| Downloading the job ||
3|The client rates the freelancer and clicking the rate button || Adding rate the rate field of freelancer  ||
4|The freelancer rates the client and clicking the rate button || Adding rate the rate field of client ||
5|The client writes a comment and clicking the comment button|"It is done just like I order"|Adding comment the class of freelancer||
6|The freelancer writes a comment and clicking the comment button |"paid in time"| Adding comment the class of client ||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer sets the status of project as finished|| Job is done ||
2|Client gets the status of project || Job is avaiable||
3|The client doesn't have enough money || "Error: dont have enough money to get job||

# Test Case ID: Recommendation System
**Title:** Recommendation

**Test Priority:** High

**Test Scenario:** A registered or  guest user is at homepage and recommendant projects are displayed.

**Test Purpose:** To test if recommendation mechanism works perfectly.

**Designed by:** İsmet Dağlı

**Design date:** 02/04/2018

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.1.5 Recommendation System

**Preconditions:** 
1. Guest user is not logged in.
1. Latest visited content list is available.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Guest User opens the login page || Login page will appear||
2|Guest User types email and password |"ID: mehmet_yigit@gmail.com PW: 5801a.38"|valid||
3|Guest User click the login page ||succesful login||
4|The system requests the latest content list||Recommendant contents are displayed at homepage||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Guest User opens the login page||Login page will appear||
2|Guest User types email and password |"ID: mehmet_yigit PW: 5801a.38"|invalid||
3|Guest User click the login page ||unsuccesful login||
4|The system requests the latest double content list||Recommendant contents are displayed at homepage||

# Test Case ID:AddingBalance
**Title:** Adding balance to user balance

**Test Priority:** Medium

**Test Scenario:** A registered user want to add a balance.

**Test Purpose:** To test if deposit mechanism works perfectly.

**Designed by:** Mehmet Çalım

**Design date:** 07/01/2019

**Executed by:** -

**Execution date:** -

**Related Requirements:** 1.2.1.8.1, 1.2.1.8.1.1(Financial Transaction)

**Preconditions:** 
  A registered user logged in successfully.

## Table
Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|User logged in successfully to Gratelancer || Redirection to homepage feed.||
2|Then user clicked "Profile" button.|| Redirection to her profile page and her details are showed.||
3|The user clicked "Deposit" button and entered a deposit value || Deposit value is loaded to user's balance.  ||
4|Then user logged out and logged in again. Then moved to profile page to check balance again || Balance is showed with a value that is deposited recently. ||

Steps  | Steps of Testing  |  Test Data    | 	Expected Output    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|A guest visited Gratelancer and is redirected to homepage.|| Homepage feed is showed ||
2|Then she clicked "Profile" button || Neither profile section nor deposit section are showed and she is redirected to login/register page. ||

