Welcome to the wiki of the project for an Automated Conference/Event Organizing Web System for EEVR (Estonian Virtual and Augmented Reality Association)!

Our aim is to develop a web platform that will help reduce the workload of project managers by automating various planning and management tasks. It would be able to handle tasks such as scheduling speakers, creating programs and managing dynamic information. 

[Product Vision](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Product-Vision)

[Functional requirements - High Level ](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Functional-requirements-%E2%80%90-High-level)

[Use Cases](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases)

[Non-Functional requirements](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Non%E2%80%90Functional-requirements)

[Project Plan](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Project-Plan)

# Release Notes: Version 1.1.0 – October 2024
### New Features:
* **Register as a Speaker:**
    * **New Functionality:** Speakers can now register for the event via the “Register” page.
    * **Details Collected:**
        * Name, email, short bio, talk title, and additional details like travel and accommodation information.
        * Speakers can also upload files such as profile pictures and presentation slides.
    * **Validation:** Form includes validation for required fields like name, email, and talk title. A reminder is displayed if the speaker does not upload slides before the deadline.
    * **Success/Error Messaging:** Clear feedback is provided after form submission indicating whether the registration was successful or if an error occurred.
* **Become a Partner:**
    * **New Contact Form:** A new contact form has been added on the “Become a Partner” page, allowing partners to enter their contact information and message.
    * **Details Collected:**
        * The form captures the partner's name, email, and message.
    * **Pending Functionality:** While the form is fully implemented on the frontend, backend functionality to handle submissions and notifications is still in development. Expected delivery in Iteration 3.


### Known Issues:
* Partner options not yet available. The “Become a Partner” page has yet to include information about the different partnering options. Expected fix in Iteration 3. Issue [#16](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/16) 
* Continuous Integration Build Errors. Currently, the build process is failing due to multiple webpack errors. There are multiple importing errors (existing modules not recognized).  Expected fix in Iteration 3. Issue [#64](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/64) 
* Registration form does not empty upon submission. Currently, once the form is submitted but the speaker does not yet return to the main page, then the form fields are not emptied. But once the speaker returns to the main page, and navigates to the Registration page again, then the form is empty. Expected fix in Iteration 3. Issue [#86](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/issues/86) 
