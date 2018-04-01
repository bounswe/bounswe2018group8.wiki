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
Steps  | 	Test Steps  |  Test Data    | 	Expected Data    |   Actual Output| 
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
Steps  | 	Test Steps  |  Test Data    | 	Expected Data    |   Actual Output| 
:---: | :---: | :---: | :---: | :---: | 
1|Freelancer presses the Interact button on the Client's page|(The Interaction has not been started before)|A chat page appears||
2|Freelancer sends a text message|"Hello ! "|The text message is received on the Client's end||
3|Freelancer sends a file|file.fl (<=25 MB)|The file is received on the Client's end||
4|Freelancer sends a file|file.fl (>25 MB)|Error is given to the freelancer due to the big size of the file||
5|Client presses the Interact button on the Freelancer's page|(The Interaction has not been started before)|A chat page appears||
6|Client sends a text message|"Hello ! "|The text message is received on the Freelancer's end||
7|Client sends a file|file.fl (<=25 MB)|The file is received on the Freelancer's end||
8|Client sends a file|file.fl (>25 MB)|Error is given to the Client due to the big size of the file||

