# Project roles

The project roles for our team members are flexible, as we will all be helping each other out during the iterations, as well as checking and approving each other’s done work.

**Marlene Ibrus**: Lead Programmer, Requirements Engineer, API Specialist, Tester

* Iteration 1: finishing writing functional requirements and issues, creating one use case, creating the project scope, creating the project structure
* Iteration 2: Implementing the database, implementing continuous integration, overlooking and adding to the code for the Speaker and Partner pages, completing the tests for the initial pages, writing the release notes
* Iteration 3: Trying to get Payload system working, writing tests, working on and updating continuous integration, writing the release notes
* Iteration 4: Working on continuous integration, non-functional requirements testing, writing the release notes, working with Payload, writing the project summary

**Rahel Pettai**: Lead Requirements Engineer, Front-End Developer, Designer, Tester

* Iteration 1: writing most functional requirements, creating one use case
* Iteration 2: Writing the detailed requirements, communicating with the customer and the previous developer,  updating the wiki, creating the UI mockups
* Iteration 3: Trying to get Payload system working, communicating with the customer and the previous developer, implementing features to the Partner page, updating UI for the Speaker page
* Iteration 4: Ticket sales system with Stripe, promotional picture generation, implementing features on the Partner page, design modifications, writing the project summary

**Pärl Pind**: Project Manager, Requirements Engineer, Full-Stack Developer, Tester

* Iteration 1: creating Wiki base, writing Project Vision, the beginning of Project Plan and customer minutes, writing issues
* Iteration 2: Writing tests for the initial pages, updating the wiki, writing the scope, writing the use case acceptance tests
* Iteration 3: Trying to get Payload system working, updating the wiki, implementing the AI social media post generation for the speaker page
* Iteration 4: Writing Cypress tests, updating the wiki, improving the AI prompt, writing the project summary, writing Internal Acceptance Testing plan

**Elis Vingisar**: Project Lead, Requirements Engineer, Back-End Developer, Tester

* Iteration 1: leading mentor and client sessions, writing non-functional requirements and some of Project Plan, creating Issue Tracker
* Iteration 2: Implementing the initial Speaker and Partner pages for the application, writing the scope, leading the team
* Iteration 3: Trying to get Payload system working, updating the wiki, implementing the AI social media post generation for the speaker page
* Iteration 4: Setting up structures in Payload, overseeing the project, writing the project summary, working on a possible CMS, improving the pages

# Communication means

The members of the team are going to communicate using an online group chat/voice calls as well as having weekly real life meet-ups to discuss the project solutions face to face. We are communicating with the customer via e-mails and Zoom, with our first Zoom session taking place on September 25th at 15.00. Zoom sessions with the customer are happening every 2-3 weeks, with our second meeting taking place on October 4th at 12.00.

## Minutes from first meeting

First meeting with the customer took place on September 25th 15.00 in Zoom. All team members were present, as well as our EEVR primary contact Eva Roosaar. We also recorded the session so we could easily refer back to the thoughts expressed on the topics. During the meeting we discussed topics such as the requirements and wishes for the different pages, the AI system, the ticket system, etc. We were told the pages for the speakers and partners should be link-based so the general public couldn’t reach them. Eva also explained her vision for the AI generated social media posts, which should offer the speakers a chance to conveniently post the generated post in their social media, for example by copying the post. 

She also mentioned that she would like it if the system could send a reminder to the speaker, if they haven’t filled out all the fields before the event, but this functionality is not a necessity. 
Additionally, Eva suggested the overall design should be similar to the current website design, and she will try to find the previously used resources so we could easily implement similar designs. 

We agreed to continue communicating via emails and occasionally have Zoom meetings when necessary, but we didn’t set up a time for the next one. Eva promised to reach out to the Realiti.Express website developers to ask about different details regarding the website’s current workings, including allowing us to see the current code for the website, and said she’ll let us know what she finds out.

## Minutes from the second meeting

The second meeting with the customer took place on October 4th at 12.00 in Zoom. The meeting was quite brief, as our team clarified when we would get access to the Realiti.Express website code. We received the zip file with the code as well as the contact info for the website developer later that day. During the Zoom meeting, we also discussed the plans for the speaker page and pondered over different solutions for how the speakers should access the page. Further questions were later sent over email.

## Minutes from the third meeting

(Although meetings for updating the customer have taken place between the minutes detailed in this wiki, as they were short and nothing new was discussed, the minutes for these meetings are not added to the wiki.)

The third meeting with the customer took place on November 13th at 15.15 in Zoom. Our team showcased our progress since the Demo session, including an updated UI for the Speaker page, as well as the progress made with the Partner page. We discussed our different options for the Login/Signup for the Speakers, but decided, that implementing such a feature is not the most important for this project, as access to the Speaker and Partner pages could be through a sent personally to the necessary people. We also agreed that for the rest of Third Iteration, we should prioritize the AI social media post generation. Eva briefly showed us her admin view for the webpage on Payload and gave us more notes on what to improve for the Speaker page (for example, change the upload for picture -> upload of photo). 

# Work process


### How and using what materials the customer is going to understand what you are going to build?
- The customer will understand what we are building by accessing our repository and Wiki, where all relevant information and documentation will be available. Additionally, we will hold regular meetings to discuss progress and gather feedback, ensuring clear and continuous communication.

### How do you determine that the customer is accepting your solution proposal?
- We will know the customer accepts our solution by setting specific criteria for each part of the project and having approval meetings. We will keep in touch through regular meetings and emails to get their feedback. If necessary, we will also show them working models or demos of our project to ensure they are satisfied with our progress.

### How you are internally going to build the accepted solution (who assigns the tasks, who is going to implement it, will the tests be written, will code be reviewed, who is going to verify, who is doing the validation, etc.)?
- Our approach to building the accepted solution will involve frequent communication and teamwork, as we are all learning the process. The Project Manager or Team Lead will recommend task assignments, but we will work together on each task to share knowledge and experience. We will monitor our progress with GitHub issues and maintain quality through joint testing and peer code reviews, ensuring the solution meets the necessary requirements.

### When do you consider something ready to be delivered to the customer for review?
- A task is ready for customer review when we have completed the development, passed all tests without critical issues, had the code checked and approved by team members, and ensured all documentation is up-to-date.

### How do you gather feedback from the customer and/or end users?
- We will gather feedback from the customer through regular meetings and direct communication channels such as emails and messages. These interactions will help us understand their needs and address any concerns promptly. Additionally, if needed, we will organize sessions where the customer can interact with the product and provide immediate feedback, ensuring we capture any usability issues and suggestions for improvement.

### What is the definition of DONE on a task?
- We consider a task “DONE” when it is completely implemented, successfully tested, the code has undergone peer review and approval, all relevant documentation is current, and the customer has confirmed it meets their requirements.

# Scope 
## Iteration 1 (2 weeks)
**Goal:** The goal of this iteration is to describe the purpose of our product through plans and the necessary requirements.
### Actions:
* Requirement Elicitation (Total time 13h)
    * Conducting the first interview with the client (1h estimate and actual)
    * Documenting and writing functional requirements[ #3](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/3) (High priority) (8h estimate and actual)
    * Documenting and writing non-functional requirements[ #5](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/5) (High priority) (3h estimate, 4h actual)
* Creating the Wiki[ #1](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/1) (High priority) (0.5h estimate, 2h actual)
* Writing the product vision[ #2](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/2) (High priority) (0,5h estimate, 1,5h actual)
* Writing use cases[ #4](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/4) (High priority) (3h estimate and actual)
* Writing the project plan[ #6](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/6) (High priority) (4h estimate, 6h actual)
* Establishing Project structure[ #29](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/29) (High priority) (1h estimate, 2h actual)

### Deliverables
* Product Vision 
* Wiki
* Version Control System
* Project Plan
* Non-Functional Requirements Document
* Functional Requirements Document
* Use Cases

## Iteration 2 (3 weeks, 90 h)
**Goal**: The main goal of this iteration is (i) to implement the core functionality of the speaker submitting their information, (ii) to implement the base for the partner page and (iii) detailing requirements. 

### Actions:
* ### Implementing User Stories/Use Cases
    * [Use Case to implement - UC2 ~ Submit Speaker Information](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc2--submit-speaker-information)
        * Implementing the front-end for the Speaker Form page [ #9](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/9) [ #10](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/10) [#30](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/30) (12 h estimated and actual)
        * Implementing the back-end logic for saving speaker information [#31](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/31) (12 h estimated, 13h actual)
        * Implementing a connection to database for storing speaker information [#32](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/32) (3h estimated, 4h actual)
        * Implementing unit testing for Speaker Form backend [#34](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/34) (4 h estimated and actual)
    * ### Functionality to implement
        * Implementing a Partner Page (UI) [#15](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/15) [#18](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/18) (5h estimated and actual)
        * Implementing tests for the Partner page [#61](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/61) ( 3h estimated and actual)
        * Travel information form for the speakers [#12](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/12) (3h estimated, 1.5h actual)
* Implementing Continuous Integration for building the application and error handling [#38](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/38) (3h estimated, 4h actual)
    * Deploying the build on a server [#39](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/39) (2h estimated, 4h actual)
* Detailing Project Scope and Requirements
    * Detailing Issues necessary for Iteration 3 and 4, making corrections to Issues related to Iteration 2, if necessary [#40](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/40) [#41](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/41) (High priority)(1.5h estimated, 3h actual)
    * Detailing Project Scope, specifying requirements [#7](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/7) [#42](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/42) [#57](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/57) (High priority)(3h estimated, 4h actual)
    * Writing detailed requirements and use case acceptance tests [#58](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/58) (3h estimated, 6h actual)
    * Conducting an interview with the client (1h estimated and actual)
* Writing Release notes [#47](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/47)(High priority)(2h estimated and actual)

### Deliverables
* Creating Speaker Form model (UI + backend)
* Creating Partner Form base (UI)
* Continuous Integration reports
* Unit test reports
* Detailed requirements with use case acceptance tests
* Project Scope for Iteration 3 and Iteration 4 
* Release notes


## Iteration 3 (4 weeks,  4 x 30h)
**Goal**: The goal of this iteration is to (i) implement CMS, (ii) core functionality related to AI generation (iii) identifying the final form of functional and non-functional requirements.

### Actions:
* Implementing User Stories/Use Cases 
    * [UC1 ~ Input and Update Event Details with Visual Agenda](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc1--input-and-update-event-details-with-visual-agenda)
        * Implementing the front-end for the Schedule page [#26](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/26) [#27](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/27) (5h)
        * Implementing the back-end logic for Schedule page [#82](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/82)(12 h)
        * Implementing a CMS [#25](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/25) (3h)
        * Implementing testing [#65](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/65) (3h)
    * [UC3 ~ Authenticating Project Manager Account](https://github.com/marleneibrus/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc3--authenticating-project-manager-account)
        * Implementing Authentication [#24](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/24) [#83](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/83) (6h)
        * Implementing testing [#66](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/66) (2h)
    * [UC4 ~ Generating Content For Social Media with AI](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc4--generating-content-for-social-media-with-ai)
        * Implementing an AI-powered social media post generating tool [#23](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/23) (8h estimated, 16h actual)
        * Implementing testing [#70](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/70) (3h)
    * [UC7 ~ Managing Partnership Options](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc7--managing-partnership-options)
        * Implementing different partnership options (UI + backend) [#37](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/37) [#36](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/36) [#35](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/35) [#16](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/16)(6h estimated, 8h actual)
        * Implement testing [#61](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/61) (3h estimated, actual 4h)
    * [UC8 ~ Customizing Sponsorship Offerings](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc8--customizing-sponsorship-offerings)
        * Option to customize a suitable partnership offering (UI + backend) [#36](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/36) [#35](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/35) [#17](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/17) (3h estimated, 4h actual)
        * Implement testing [#67](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/67) (2h)
    * [UC10 ~ Accessing Event Schedule](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc10--accessing-event-schedule)
        * Implementing the event schedule page for the attendees [#21](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/21) (6h)
        * Implement testing [#68](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/68) (1h)
* Implementing other smaller features (7h)
    * Information editing for speakers [#33](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/33) (3h)
* Continuous Integration process continuation [#39](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/39) [#77](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/77) (8h estimated, 12h+ actual)
* Identifying all of the requirements [#78](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/78) (5h estimated and actual)
* Clearly defining the scope for Iteration 4 [#78](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/78) (2h estimated and actual)
* Writing release notes [#69](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/69) (2h estimated and actual)
* Fixing bugs [#64](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/64) (6h estimated, 30h+ actual)

### Deliverables
* Completed partner page
* Signup/Login systems for the admins
* AI Social Media Content
* Automated tests
* Final functional/non-functional requirements
* Continuous Integration running automated tests
* Continuous Integration reports
* Complete scope
* Test reports
* Release notes



## Iteration 4 (3 weeks, 4 x 30h h)
**Goal:** The goal for this iteration is to deliver a finished product. As the 3rd Iteration brought many errors regarding Payload, our aim for the 4th Iteration is to complete all the use cases left incomplete from these errors. The goal is to have implemented all of the requirements, create tests for the application, verify non-functional requirements and conduct internal acceptance testing.

### Actions:
* User Stories / Use Cases to Implement: 
    * [UC5 ~ Notifying Speaker When Schedule Changes](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc5--notifying-speaker-when-schedule-changes)
        * Implementing notifications for the speaker for schedule changes  [#13](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/13) (6h)
        * Implementing testing [#71](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/71) (4h)
    * [UC6 ~ Notifying The Speaker If The Form Isn’t Fulfilled](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc6--notifying-the-speaker-if-the-form-isnt-fulfilled)
        * Implementing notifications if the speaker form is not filled out properly [#48](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/48) (6h)
        * Implementing testing [#72](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/72) (4h)
    * [UC9 ~ Purchasing Tickets](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc9--purchasing-tickets)
        * Sale system for the attendees (UI + backend) [#20](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/20) [#84](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/84) (14h)
        * Implementing testing [#74](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/74) (4h)
    * [UC11 ~ Leaving Feedback For The Event](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc11--leaving-feedback-for-the-event)
        * Implementing a feedback form (UI + backend) [#22](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/22) (10 h)
        * Implementing testing [#75](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/75) (4h)
    * [UC12 ~ Accessing Event Analytics](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc12--accessing-event-analytics)
        * Implement feedback summaries for the admins (UI + backend) [#28](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/28) (6h)
        * Implementing testing [#76](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/76) (6h)
* Fixing problems with Payload, which allows to fully implement previous incomplete use cases from Iteration 3:
    * [UC1 ~ Input and Update Event Details with Visual Agenda](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc1--input-and-update-event-details-with-visual-agenda)
        * Implementing the front-end for the Schedule page [#26](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/26) [#27](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/27) (5h)
        * Implementing the back-end logic for Schedule page [#82](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/82)(12 h)
        * Implementing a CMS [#25](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/25) (3h)
        * Implementing testing [#65](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/65) (3h)
    * [UC3 ~ Authenticating Project Manager Account](https://github.com/marleneibrus/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc3--authenticating-project-manager-account)
        * Implementing Authentication [#24](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/24) [#83](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/83) (6h)
        * Implementing testing [#66](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/66) (2h)
    * [UC10 ~ Accessing Event Schedule](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc10--accessing-event-schedule)
        * Implementing the event schedule page for the attendees [#21](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/21) (6h)
        * Implement testing [#68](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/68) (1h)
* Verify non-functional requirements [#54](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/54) [#53](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/53) [#52](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/52) [#51](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/51) [#50](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/50) [#49](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/49) (16h)
* Continuous Integration process continuation [#79](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/79) (8h)
* Writing internal acceptance testing [#80](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/80) (4h)
* Writing release notes [#73](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/73) (1h)
* Fixing bugs [#90](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/90) (16h)


### Deliverables:
* Functional final product
    * Sale system for the customers
    * Feedback forms
    * Signup/Login systems for the admins
    * Event Schedule Input and Visualization (UI + backend)
* CMS Implementation & Integration
* Continuous Integration reports
* Continuous Integration running automated tests
* Continuous Integration environment able to build, deploy and test the application
* Internal acceptance testing
* Release notes
