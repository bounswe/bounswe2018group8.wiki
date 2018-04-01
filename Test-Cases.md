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


