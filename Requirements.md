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

* **Messaging** : A mechanism with which freelancer and client will be able to communicate privately.

* **Dashboard** : A collection of data displayed in a graphical layout.


##  1. Functional Requirements
* **1.1** System Requirements
   * **1.1.1** Search Engine
      * **1.1.1.1** Semantic Search
         - Semantic tagging shall be used for description of posts. Wikidata API may be utilized.
      * **1.1.1.2**  Filtered Search
         - The search engine shall support filtering by category and price.
   * **1.1.2** Project Creation Mechanism
      - The system shall allow clients to create projects.
   * **1.1.3** Bidding Mechanism
      - There shall be a bidding mechanism such that the biddings of the freelancer shall only be seen by the corresponding client.
   * **1.1.4** Freelancer Client Interaction
      - There shall be an embedded messaging mechanism between the freelancer and the client through out the project development. This mechanism shall be disabled once the project is completed.
   * **1.1.5** Recommendation System
      - There shall be a recommendation mechanism which provides functionalities both for freelancers and clients. 
      - The freelancers shall be recommended new projects based on previously completed projects, interest areas and fee.
      - The clients shall be recommended freelancers based on shared project participation, project content and specifications.
   * **1.1.6** Notification System
      - Any change in the project description shall be notified to freelancers who made a bid on the project.
   * **1.1.7** Browsing
      - A user shall be able to view the public projects on the home page.
      - A client shall be able to view the recommended freelancers.
      - A freelancer shall be able to view the recommended projects.
* **1.2** User Requirements
   * **1.2.1** Registered User Requirements
      * **1.2.1.1** Project Creation
         - A user shall be able to create a project with providing the necessary information at least description, heading and attachments.
      * **1.2.1.2** Profile Creation
         - A user shall have a profile page and he/she shall be able to enter his details, experiences and so on to his/her profile.
      * **1.2.1.3** Feedback
         * **1.2.1.3.1** Rating
            - A client shall be able to rate the freelancer that works on the project after the client approves the project is ended
         * **1.2.1.3.2** Comment
            - A user shall be able to leave a comment about his/her freelancer/client, after the project has been completed.
      * **1.2.1.4** Reporting
         - A user shall be able to report the other after he/she encounters an inconvenience.
      * **1.2.1.5** Searching
         - The user shall be able to search a project with a given set of keywords
         - The system shall be able to provide a search mechanism that sorts the results according to the similarities with the provided search keywords
      * **1.2.1.6** Messaging
         - Freelancer and Client shall be able to communicate privately after agreeing on the job.
      * **1.2.1.7** Changing Mode 
         - A user shall be able to switch modes between Client Mode and Freelancer Mode.
      * **1.2.1.8** Bidding
         - A freelancer shall be able to bid on an open project.
      * **1.2.1.9** Financial Transaction
         - A user shall be able to load money to his/her account.
      * **1.2.1.10** Project Submission
         - A freelancer shall be able to submit his/her project
      * **1.2.1.11** Freelancer Selection
         - A client shall be able to select the freelancer who has made a bid to his/her project.
   * **1.2.2** Non Registered User Requirements
      * **1.2.2.1** Signing Up
         - A non-registered user shall be able to sign up to the service.
      * **1.2.2.2** Login
         - A guest user shall be able to enter the system with his/her username and password.
      * **1.2.2.3** Visibility
         - A non-registered user shall be able to see limited number of projects then requested to sign up.
   * **1.2.3** Admin
      * **1.2.3.1** Examining Reports
         - An Admin shall be able to examine reports that have been send by registered users.
      * **1.2.3.2** Control Dashboard
         - An Admin shall be able to control dashboard.
      * **1.2.3.3** Blocking
         - An Admin shall be able to block some registered users' some or all activities or their profile who violate some certain rules.



##  2.Non-Functional Requirements
* **2.1** Privacy
   * **2.1.1** Anonymity
      - A user shall be able to protect his/her anonymity by not sharing his/her real identity.
   * **2.1.2** Project Privacy
      - A client shall be able to choose whether he/she wants his/her project to be public or private.
* **2.2** Security
   * **2.2.1** Financial Transactions
      - Financial transactions should be secure and reliable.
   * **2.2.2** Password Requirements
      - To be able to sign up users shall be required to have a secure password.
* **2.3.** System Properties
    - The implementation should follow the standards introduced by the World Wide Web Consortium(W3C).
* **2.4** Response Time
    - A request made to the server should be responded in no more than 5 seconds.
* **2.5** Storage Requirements
    - A user shall be able to store at least reasonable(to be decided later) amount of data.
* **2.6** Usability
    - The platform shall be easy to use and easily learnable.


***

