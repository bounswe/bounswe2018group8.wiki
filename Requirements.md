## Glossary
* **System** : The entire application with every feature, for both web and Android.

* **Guest** : A person who is not signed in or signed up yet.

* **User** : A person who is registered to the system.

* **Username** : A unique string that identifies a user.

* **Password** : A secret string that is used to prove users' right to enter the system.

* **Profile page** : A page that contains information about the corresponding user.

* **Project** : An assignment that is created by a user on the system.

* **Tag** : A distinctive string that describes a feature about projects.

* **Admin** : A person who is able to control the system.

* **Client** : A user who creates new projects on the system.

* **Freelancer** : A user who develops the projects that are given by the client.
 
* **Bidding** : A mechanism with which freelancer states his desired salary for a project.

* **Rating** : A mechanism which helps users to evaluate another user.

* **Messaging** : A mechanism with which freelancer and client can communicate privately.


##  1.Non-Functional Requirements
* **1.1** Privacy
   * **1.1.1** Anonymity
      - Every user shall be able to protect his/her anonymity by not sharing his/her real identity.
   * **1.1.2** Project Privacy
      - A client shall be able to choose whether he/she wants his/her project to be public or private.
* **1.2** Security
   * **1.2.1** Financial Transactions
      - Financial transactions should be secure and reliable.
   * **1.2.2** Password Requirements
      - To be able to sign up users shall be required to have a secure password.
* **1.3.** System Properties
    + The implementation should follow the standards introduced by the World Wide Web Consortium(W3C).
* **1.4** Response Time
    + Every request made to the server should be responded in no more than 5 seconds.
* **1.5** Storage Requirements
* **1.6** Usability
* **1.7** Process Requirements

***

##  2. Functional Requirements
* **2.1** System Requirements
   * **2.1.1** Search Engine
      * **2.1.1.1** Semantic Search
         - Semantic tagging shall be used for description of posts. Wikidata API may be utilized.
      * **2.1.1.2**  Filtered Search
         - The search engine shall support filtering by category and price.
   * **2.1.2** Project Creation Mechanism
   * **2.1.3** Bidding Mechanism
      - There shall be a bidding mechanism such that the biddings of the freelancer shall only be seen by the corresponding client.
   * **2.1.4** Freelancer Client Interaction
      - There shall be an embedded messaging mechanism between the freelancer and the client through out the project development. This mechanism shall be disabled once the project is completed.
   * **2.1.5** Recommendation System
      - There shall be a recommendation mechanism which provides functionalities both for freelancers and clients. 
      - The freelancers shall be recommended new projects based on previously completed projects, interest areas and fee.
      - The clients shall be recommended freelancers based on shared project participation, project content and specifications.
   * **2.1.6** Notification System
      - Any change in the project description shall be notified to freelancers who made a bid on the project.
* **2.2** User Requirements
   * **2.2.1** Registered User Requirements
      * **2.2.1.1** Project Creation
         - Every user shall be able to create a project.
      * **2.2.1.2** Profile Creation
         - A user shall have a profile page and he/she shall be able to enter his details, experiences and so on to his/her profile.
      * **2.2.1.3** Feedback
         * **2.2.1.3.1** Rating
            - A user shall be able to rate his/her freelancer/client, but only if the project has been finished.
         * **2.2.1.3.2** Comment
            - A user shall be able to leave a comment about his/her freelancer/client, but only if the project has been finished.
      * **2.2.1.4** Reporting
         - A user shall be able to report the other if he/she encounters an inconvenience.
      * **2.2.1.5** Searching
         - Every user shall be able to make searches (preferably semantic-tag search or filtered search).
      * **2.2.1.6** Messaging
         - Freelancer and Client shall be able to communicate privately after agreeing on the job.
      * **2.2.1.7** Changing Mode 
         - A user shall be to switch modes between Client Mode and Freelancer Mode.
      * **2.2.1.8** Bidding
         - Every freelancer shall be able to bid on an open project.
      * **2.2.1.9** Financial Transaction
         - Every user shall be able to load money to his/her account.
      * **2.2.1.10** Project Submission
         - A freelancer shall be able to submit his/her project
   * **2.2.2** Non Registered User Requirements
      * **2.2.2.1** Signing Up
         - A non-registered user shall be able to sign up to the service.
      * **2.2.2.2** Login
      * **2.2.2.3** Visibility
         - A non-registered user shall be able to see limited number of projects then requested to sign up.
   * **2.2.3** Admin
      * **2.2.3.1** Examining Reports
         - An Admin shall be able to examine reports that have been send by registered users.
      * **2.2.3.2** Control Dashboard
         - An Admin shall be able to control dashboard.
      * **2.2.3.3** Blocking
         - An Admin shall be able to block some registered users' some or all activities or their profile who violate some certain rules.


