In addition to the high-level functional requirements, we have provided two of them as use case specifications.



# UC1 ~ Input and Update Event Details with Visual Agenda
[UI Mockup](https://www.figma.com/proto/ybnIgLEfD9TVOC4lOmIruX/Realiti.express-prototype?node-id=50-243&node-type=frame&t=ALenpiXIdC8d14HX-1&scaling=scale-down-width&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=50%3A243&show-proto-sidebar=1)
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to input event details, such as presentation titles, panel discussions, breaks, lunch, dates, times, and locations into the system, so that I can organize the event schedule efficiently. [#26](../issues/26) <br> I want to be able to see a visual representation of the event agenda, such as a timeline view, so that I can easily understand the flow of the event. [#25](../issues/25) <br> I want to be able to update event details, such as schedule time or changes to the event (e.g. delays, cancellations), in real-time, so that all information is accurate. [#27](../issues/27) |
| **Initiating Actor** | Project manager |
| **Actor’s Goal** | To input, edit and create a visual representation of the event agenda for effective management. |
| **Participating Actors** | The system |
| **Preconditions** | The project manager has access to the website and is logged into the system. |
| **Postconditions** | The event schedule, such as setting time for breaks, lunch, presentations, is saved and the organized view is available and can be edited later. |
| **Flows of events for main success scenario** | 1. → Project manager navigates to the Schedule page. <br> 2. ← The system loads the Schedule page and displays a schedule table. <br> 3. → Project manager clicks on the “Add Event” button. <br> 4. → Project manager enters the event title in the “Title” field. <br> 5. → Project manager selects the event time from the “Time” dropdown. <br> 6. → Project manager selects the speaker from the “Speaker” dropdown if needed. <br> 7. → Project manager clicks the “Save” button. <br> 8. ← The system validates the input details. <br> 9. ← The system saves the event details to the database. <br> 10. ← The system updates the schedule table with the new event. <br> 11. ← The system displays the visual view of the schedule. |
| **Alternate flow (Invalid input)** | 4.1.1 → Project manager leaves “Title” field empty. <br> 4.1.2 ← The system detects the invalid or incomplete input. <br> 4.1.3 ← The system highlights the incorrect fields. <br> 4.1.4 ← The system displays an error message indicating the specific fields that need correction. <br> 4.1.5 ← The system prevents saving until the details are valid. <br> 5.1.1 → Project manager leaves the “Time” field empty. <br> 5.1.2 ← The system detects the invalid or incomplete input. <br> 5.1.3 ← The system highlights the incorrect fields. <br> 5.1.4 ← The system displays an error message indicating the specific fields that need correction. <br> 5.1.5 ← The system prevents saving until the details are valid. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Project manager enters “Test new event” in the “Title” field, selects 01.01.2025 as the event time from the “Time” dropdown, selects “Test Speaker” from the “Speaker” menu, clicks the “Save” button <br> **Expected system state/outputs** <br> Input details are validated. System saves the event details to the database. The schedule is updated with the new event “Test new event” during 01.01.2025 with the speaker “Test Speaker”. Visual view of the schedule is displayed. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Project manager leaves the “Title” field empty, does not select an event time from the “Time” dropdown, clicks the “Save” button <br> **Expected system state/outputs** <br> System detects the invalid/incomplete input. The “Title” and “Time” fields are highlighted as having missing info. System displays an error message indicating the incomplete fields. Saving is prevented until the details are valid, the database is not updated until the fields are filled out correctly. |




# UC2 ~ Submit Speaker Information 
[UI Mockup](https://www.figma.com/proto/ybnIgLEfD9TVOC4lOmIruX/Realiti.express-prototype?node-id=29-80&node-type=frame&t=dBH1NgaRlemSzFtj-1&scaling=scale-down-width&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=29%3A80&show-proto-sidebar=1)
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to submit my information that’s needed for the event, so that I am well prepared. [10](../issues/10) [#31](../issues/31) [#30](../issues/30) <br> I want to be able to edit my information that is needed for the event, so that I can add or correct information. [#33](../issues/33) <br> I want to be able to submit and manage my travel details, so that my logistics are handled efficiently. [#12](../issues/12) |
| **Initiating Actor** | Speaker |
| **Actor’s Goal** | To input personal, presentation and travel details, which can be edited, and submit them for the event organizer. |
| **Participating Actors** | The system |
| **Preconditions** | Speaker has access to the webpage, is signed up to the system, and is logged in to the system. |
| **Postconditions** | The personal, presentation, and travel details are saved, can be viewed or edited later, and are submitted for the event organizers. |
| **Flows of events for main success scenario** | 1. → Speaker navigates to the Speaker Form page. <br> 2. ← The system loads the Speaker Form page and displays the form. <br> 3. ← The system displays fields for presentation title, bio, company name, slides, and travel information. <br> 4. → Speaker enters the presentation title in the “Title” field. <br> 5. → Speaker writes their bio in the “Bio” field. <br> 6. → Speaker enters their career in the “Career” field. <br> 7. → Speaker clicks the “Add Presentation” button. <br> 8. → Speaker uploads slides by selecting the file and clicking the “Upload” button. <br> 9. → Speaker enters travel information, such as arrival dates and accommodation details. <br> 10. → Speaker clicks the form’s “Save” button. <br> 11. → Speaker clicks the “Submit” button. <br> 12. ← The system validates the input details. <br> 13. ← The system saves the information to the database. <br> 14. ← The system confirms that the information has been saved successfully. |
| **Alternate flow (Invalid input)** | 4.1.1 → Speaker leaves the “Title” field empty. <br> 4.1.2 ← The system detects the missing required fields. <br> 4.1.3 ← The system displays a message prompting the speaker to complete all required fields before the end date. <br> 7.1.1 → Speaker does not upload any slides. <br> 7.1.2 ← The system detects the missing slides. <br> 7.1.3 ← The system displays a message prompting the speaker to complete all required fields before the end date. <br> 7.2.1 → Speaker uploads slides in an unsupported file format. <br> 7.2.2 ← The system detects the unsupported file format. <br> 7.2.3 ← The system displays an error message indicating the acceptable file formats (e.g., .pdf, .pptx). <br> 7.2.4 ← The system prompts the speaker to upload the slides in a valid format. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Speaker is at the Speaker Form page. The Speaker Form is loaded and displaying the form. The Speaker enters “My presentation title” in the “Title” field. The speaker writes “My name is John Doe, I am here to give my presentation.” in the “Bio” field. The Speaker enters “Professional tester” in the “Career” field. Speaker uploads presentation slides “testslides.pptx” by using the “Add presentation” button. Speaker clicks the “Save” button and the “Submit” button. <br> **Expected system state/outputs** <br> Input details are validated. System saves the Speaker information to the database. System confirms that the information has been saved successfully. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Speaker leaves the “Title” field empty, does not upload any slides, clicks the “Submit” button. <br> **Expected system state/outputs** <br> System detects the invalid/incomplete input. The System displays a message prompting the speaker to complete all required fields before the end date. |



# UC3 ~ Signing Up Speaker Account
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to sign up to the system using third-party platforms (Google, Facebook, etc.), so that I can securely access and manage my data. [#44](../issues/44) |
| **Initiating Actor** | Speaker |
| **Actor’s Goal** | To create an account that could be signed in with. |
| **Participating Actors** | The system, chosen third-party platform |
| **Preconditions** | Speaker has access to the website and doesn’t have an account. |
| **Postconditions** | Speaker has made an account. |
| **Flows of events for main success scenario** | 1. → Speaker opens the website. <br> 2. → Speaker navigates to the Speaker page. <br> 3. → Speaker clicks on the “Sign Up” link. <br> 4. → Speaker clicks on the “Sign Up with Google” button (or another third-party platform). <br> 5. ← The system sends a request to the third-party platform. <br> 6. ← The system redirects the speaker to the third-party platform’s authentication page. <br> 7. → Speaker enters their credentials on the third-party platform. <br> 8. → Speaker clicks the “Authorize” button. <br> 9. ← The third-party platform sends an authentication token to the system. <br> 10. ← The system receives the authentication token. <br> 11. ← The system creates a new account for the speaker using the token information. <br> 12. ← The system confirms the account creation. <br> 13. ← The system logs the speaker in. <br> 14. ← The system redirects the speaker to the form. |
| **Alternate flow (Invalid input)** | 7.1.1 → Speaker has previously signed up before with the same third-party platform. <br> 7.1.2 ← The system checks the authentication token. <br> 7.1.3 ← The system identifies that the token is associated with an existing account. <br> 7.1.4 ← The system logs the speaker in using the existing account. <br> 7.1.5 ← The system redirects the speaker to the form. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Speaker is on the Speaker page. Speaker clicks on the “Sign Up” link and clicks on “Sign Up with Google.” After being redirected to Google’s authentication page, Speaker enters their credentials and clicks the “Authorize” button. <br> **Expected system state/outputs** <br> After the Speaker wishes to sign up with Google, the system sends a request to Google’s authentication page. After the Speaker presses the “Authorize” button, Google sends an authentication token, which is received by the system. A new account for the Speaker is created. The system confirms the new account and logs the Speaker in. The Speaker is redirected to the Speaker Form. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Speaker has already signed up before with Google. Speaker is on the Speaker page. Speaker clicks on the “Sign Up” link and clicks on “Sign Up with Google.” After being redirected to Google’s authentication page, Speaker enters their credentials and clicks the “Authorize” button. <br> **Expected system state/outputs** <br> The system identifies that the authentication token is associated with an existing account. The system logs the speaker in using the existing account. The Speaker is redirected to the Speaker Form. |




# UC4 ~ Logging Into Speaker Account
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to login to the system with username and password, so that I can securely access and manage my data. [#19](../issues/19) |
| **Initiating Actor** | Speaker |
| **Actor’s Goal** | To log in to the speaker account. |
| **Participating Actors** | The system, chosen third-party platform |
| **Preconditions** | Speaker has access to the website and has an account, but hasn’t logged in. |
| **Postconditions** | Speaker has successfully logged in. |
| **Flows of events for main success scenario** | 1. → Speaker opens the website. <br> 2. → Speaker navigates to the Speaker page. <br> 3. → Speaker clicks on the “Login” link. <br> 4. → Speaker clicks on the “Login with Google” button (or another third-party platform). <br> 5. ← The system sends a request to the third-party platform. <br> 6. ← The system redirects the speaker to the third-party platform’s authentication page. <br> 7. → Speaker enters their credentials on the third-party platform. <br> 8. → Speaker clicks the “Authorize” button. <br> 9. ← The third-party platform sends an authentication token to the system. <br> 10. ← The system receives the authentication token. <br> 11. ← The system compares the received token with existing tokens in the database. <br> 12. ← The system confirms the token matches an existing account. <br> 13. ← The system logs the speaker in. <br> 14. ← The system redirects the speaker to the form. |
| **Alternate flow (Invalid input)** | 11.1.1 ← The system hasn’t seen the authentication token in the database yet. <br> 11.1.2 ← The system determines that the token does not match any existing account. <br> 11.1.3 ← The system displays an error message indicating that there is no account associated with these credentials. <br> 11.1.4 ← The system prompts the speaker to sign up or use different credentials. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Speaker is on the Speaker page. Speaker clicks on the “Login” link and clicks on “Login with Google.” After being redirected to Google’s authentication page, Speaker enters their credentials and clicks the “Authorize” button. <br> **Expected system state/outputs** <br> After the Speaker wishes to login with Google, the system sends a request to Google’s authentication page. After the Speaker presses the “Authorize” button, Google sends an authentication token, which is received by the system. The existing account is found in the database. The system confirms the existing account and logs the Speaker in. The Speaker is redirected to the Speaker Form. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Speaker has not already signed up with Google. Speaker is on the Speaker page. Speaker clicks on the “Login” link and clicks on “Login with Google.” After being redirected to Google’s authentication page, Speaker enters their credentials and clicks the “Authorize” button. <br> **Expected system state/outputs** <br> The system identifies that the authentication token is not associated with an existing account. The system gives an error message indicating that there is not an existing account with those credentials, prompting the Speaker to use different credentials or to sign up with a new account. |




# UC5 ~ Authenticating Project Manager Account
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to log in to the system with a username and password, so that I can securely access and manage event data. [#24](../issues/24) |
| **Initiating Actor** | Project manager |
| **Actor’s Goal** | To log in to the system (to admin page) with their credentials. |
| **Participating Actors** | The system |
| **Preconditions** | Has access to the website and has an admin account. |
| **Postconditions** | Is logged in to the admin page. |
| **Flows of events for main success scenario** | 1. → Project manager opens the website. <br> 2. → Project manager clicks on the “Admin Login” link. <br> 3. → Project manager types their username into the “Username” field. <br> 4. → Project manager types their password into the “Password” field. <br> 5. → Project manager clicks the “Login” button. <br> 6. ← The system receives the username and password. <br> 7. ← The system checks the username against the database. <br> 8. ← The system verifies the password for the corresponding username. <br> 9. ← The system confirms the credentials are valid. <br> 10. ← The system creates a session for the project manager. <br> 11. ← The system redirects the project manager to the admin page. |
| **Alternate flow (Invalid input)** | 2.1.1. → Project manager types an incorrect username into the “Username” field. <br> 2.1.2 ← The system receives the incorrect username. <br> 2.1.3 ← The system checks the username against the database. <br> 2.1.4 ← The system finds that the username doesn’t match. <br> 2.1.5 ← The system displays an error message indicating that the credentials are invalid. <br> 2.1.6. ← The system prompts the project manager to retry entering their credentials. <br> 4.1.1. → Project manager types an incorrect password into the “Password” field. <br> 4.1.2 ← The system receives the incorrect password. <br> 4.1.3 ← The system checks the password against the database. <br> 4.1.4 ← The system finds that the password doesn’t match. <br> 4.1.5 ← The system displays an error message indicating that the credentials are invalid. <br> 4.1.6. ← The system prompts the project manager to retry entering their credentials. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Project Manager is on the “Admin Login” page. They type their secret testadmin username as their username. They type the secret testadmin password as their password. They click on the “Login” button. <br> **Expected system state/outputs** <br> The system receives the project manager’s secret username and password. The username is checked against the database. The password is verified for the corresponding username. The system confirms the valid credentials. A session is created for the project manager. Project manager is redirected to the admin page. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Project Manager is on the “Admin Login” page. They type the wrong secret testadmin username “testwrong” as their username. They type the secret testadmin password as their password. They click on the “Login” button. <br> **Expected system state/outputs** <br> The system receives the project manager’s secret username and password. The username is checked against the database. The system will not find the wrong username “testwrong” from the database; an error message is displayed indicating that the credentials are invalid. Project manager is given an option to retry entering the correct credentials. |




# UC6 ~ Generating Content For Social Media with AI
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to automatically generate content for social media, such as caption for a post, so that I can enhance marketing with minimal effort. [#23](../issues/23) <br> I want to be able to automatically generate content for social media, such as caption for a post, so that I can promote my presentation with minimal effort. [#23](../issues/23) |
| **Initiating Actor** | The system (AI), Speaker |
| **Actor’s Goal** | To provide a social media caption generated from personal information. |
| **Participating Actors** | Speaker |
| **Preconditions** | Speaker has access to the website, has signed up, has logged in, and has provided necessary personal information. <br> The system has access to the necessary personal information and context for generating content with an AI model. |
| **Postconditions** | A social media caption is generated and presented to the user for review and use. |
| **Flows of events for main success scenario** | 1. → The speaker opens the website. <br> 2. → The speaker navigates to the Speaker Form on the Speaker page. <br> 3. → The speaker clicks the “Generate Social Media Caption” button. <br> 4. ← The system receives the input data. <br> 5. ← The system analyzes the data to understand the context. <br> 6. ← The system uses AI algorithms to create a caption. <br> 7. ← The system shows the generated caption on the screen. <br> 8. → The speaker reads the generated caption. <br> 9. → The speaker makes edits directly in the text field if needed. <br> 10. → The speaker clicks the “Save” button. <br> 11. ← The system saves the edited caption to the database. |
| **Alternate flow (Invalid input)** | 3.1.1. → The user has provided incomplete data for generating content. <br> 3.1.2 ← The system highlights the empty fields needed for the content generation. <br> 3.1.3. ← The system prompts the user to provide the missing information to proceed. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Speaker is on the Speaker page. Speaker has their previous information saved in the form. Speaker clicks on the “Generate Social Media Caption” button. After reading the generated caption, the speaker enters their favourite emoji “🍀” at the end of the generated message, then clicks the “Save” button. <br> **Expected system state/outputs** <br> System receives the previously filled-out form input data, analyzes the data, and uses AI algorithms to create a caption. The generated caption is shown on the screen. After the speaker presses the “Save” button, the generated caption is saved with the “🍀” emoji at the end of the message into the database. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Speaker is on the Speaker page. Speaker has their incomplete previous information saved in the form. Speaker clicks on the “Generate Social Media Caption” button. <br> **Expected system state/outputs** <br> System receives the previously filled-out form input data, understands that all of the necessary fields are not filled out. System highlights the empty fields needed for the content generation and prompts the user to provide the missing information. |



# UC7 ~ Notifying Speaker When Schedule Changes
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to get notified if there are any changes made in the schedule that affect me (e.g., speaker's presentation time is changed), so that I can be well prepared. [#13](../issues/13) |
| **Initiating Actor** | The system, project manager |
| **Actor’s Goal** | To ensure the speakers get notified and are informed of changes that affect them. |
| **Participating Actors** | Speaker |
| **Preconditions** | The project manager is logged in to the website, has access to the schedule management system, and has saved at least one event scheduled. <br> At least one speaker has been scheduled. <br> The speaker is registered in the system with contact information. |
| **Postconditions** | The speaker gets notified with an email of any changes in the schedule affecting them. |
| **Flows of events for main success scenario** | 1. → Project manager opens the website. <br> 2. → Project manager clicks on the “Schedule” tab in the navigation menu. <br> 3. → Project manager selects the speaker who is canceled. <br> 4. → Project manager removes the canceled speaker from the schedule. <br> 5. → Project manager selects the following speaker to replace the canceled one. <br> 6. → Project manager updates the presentation time for the new speaker. <br> 7. → Project manager clicks the “Save” button. <br> 8. ← The system receives the updated schedule data. <br> 9. ← The system processes the updated schedule data. <br> 10. ← The system stores the updated schedule in the database. <br> 11. ← The system compares the last speaker presentation times with the previous version. <br> 12. ← The system identifies changes in the speaker’s presentation time. <br> 13. ← The system prepares a notification message detailing the changes. <br> 14. ← The system sends the notification via the selected method (e.g., email, SMS). <br> 15. → Speaker receives the notification on their device. <br> 16. → Speaker reads the notification. <br> 17. → Speaker acknowledges the change. |
| **Alternate flow (Invalid input)** | - |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Project Manager is on the “Schedule” tab. They click on the speaker who has been canceled for the event. Project Manager removes the canceled speaker from the schedule and moves up the presentation time for the next speaker. Project Manager clicks the “Save” button. <br> **Expected system state/outputs** <br> System receives the updated schedule and processes the data. The updated data is stored in the database. The replacing speaker’s presentation times are compared with the previous times in the schedule. Changes in the times are identified, and the system sends a notification to the speaker via email. |
| **Invalid Input Scenario tests** | - |



# UC8 ~ Notifying The Speaker If The Form Isn't Fulfilled
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to get reminded to submit necessary information before the event, such as presentation details, so that I can easily access them at the event. [#48](../issues/48) |
| **Initiating Actor** | The system |
| **Actor’s Goal** | To ensure the speakers get notified and are informed of changes that affect them. |
| **Participating Actors** | Speaker |
| **Preconditions** | The speaker has been registered (has signed up). |
| **Postconditions** | The speaker gets notified with an email of the unfilled form. |
| **Flows of events for main success scenario** | 1. ← The system runs a scheduled task to check the database. <br> 2. ← The system identifies speakers with missing required information. <br> 3. ← The system has a prepared reminder message. <br> 4. ← The system selects the communication method (e.g., email, SMS). <br> 5. ← The system sends the reminder to the speaker. <br> 6. → Speaker receives the reminder on their device. <br> 7. → Speaker reads the reminder message. |
| **Alternate flow (Invalid input)** | - |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> The Speaker John Doe has filled out some of the information on his Speaker Form, but has not yet added his presentation slides. The event is a week away. <br> **Expected system state/outputs** <br> The system runs a scheduled task to check the database a week before the event. The system finds that John Doe is missing his presentation slides from the form. The system has a prepared reminder message that it sends to John via email. |
| **Invalid Input Scenario tests** | - |



# UC9 ~ Managing Partnership Options
[UI Mockup](https://www.figma.com/proto/ybnIgLEfD9TVOC4lOmIruX/Realiti.express-prototype?node-id=46-97&node-type=frame&t=dBH1NgaRlemSzFtj-1&scaling=scale-down-width&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=46%3A97&show-proto-sidebar=1)
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to choose from different partnering options for the event, so that I can select the best fit for my needs and budget. [#16](../issues/16) [#35](../issues/35) [#36](../issues/36) <br> I want to be able to see the differences between different partnering options for the event, so that I can understand the differences in pricing and benefits of each partnering option. [#37](../issues/37) <br> I want to be able to submit partnership details, so that my involvement is clearly defined and visible. [#18](../issues/18) |
| **Initiating Actor** | Partner |
| **Actor’s Goal** | To manage partnership options effectively by choosing from different options and submitting details. |
| **Participating Actors** | The system |
| **Preconditions** | Partner has access to the website. |
| **Postconditions** | Partner has chosen the suitable partnering option and has submitted it for the event organizers. |
| **Flows of events for main success scenario** | 1. → Partner opens the website. <br> 2. → Partner navigates to the “Partnering Options” section. <br> 3. → Partner reviews the available partnering options. <br> 4. → Partner selects one of the three options by clicking on it. <br> 5. ← The system identifies the selected partnering option. <br> 6. ← The system displays a fillable form based on the chosen option. <br> 7. → Partner enters the company/brand’s name in the “Name” field. <br> 8. → Partner uploads the company logo by clicking the “Upload Logo” button and selecting a file. <br> 9. → Partner enters their email address in the “Email” field. <br> 10. → Partner adds any additional notes in the “Message” field. <br> 11. ← The system receives the filled form data. <br> 12. ← The system processes and stores the information in the database. |
| **Alternate flow (Invalid input)** | 7.1.1 → Partner leaves the “Name” field empty. <br> 7.1.2 ← The system detects the missing required fields. <br> 7.1.3 ← The system highlights the empty fields. <br> 7.1.4 ← The system displays a message prompting the partner to complete all required fields. <br> <br> 8.1.1 → Partner selects a file with an unsupported format. <br> 8.1.2 ← The system detects the unsupported file format. <br> 8.1.3 ← The system displays an error message indicating the acceptable file formats (e.g., .jpg, .png). <br> 8.1.4 ← The system prompts the partner to upload the logo in a valid format. <br> <br> 9.1.1 → Partner leaves the “Email” field empty. <br> 9.1.2 ← The system detects the missing required fields. <br> 9.1.3 ← The system highlights the empty fields. <br> 9.1.4 ← The system displays a message prompting the partner to complete all required fields. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Partner “Tom’s Cakeria” is on the “Partnering Options” section. Partner reviews the available partnering options. Partner selects the smallest partnering option. Partner fills out a form, entering “Tom’s Cakeria” in the “Name” field. Partner uploads “Tomlogo.jpg” into the “Upload Logo” section. Partner adds their email address “tom@cake.com” into the “Email” field. Partner adds a note “Hello, I am Tom, I make cakes, I would like to partner with you” into the “Message” field. <br> **Expected system state/outputs** <br> The system receives the partnering option selection and displays a fillable form for Tom. The system receives the filled partnering form, processes the data, and stores it in the database. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Partner “Tom’s Cakeria” is on the “Partnering Options” section. Partner reviews the available partnering options. Partner selects the smallest partnering option. Partner leaves the “Name” field and the “Email” field empty. <br> **Expected system state/outputs** <br> The system receives the partnering option selection and displays a fillable form for Tom. The system detects that the filled-out form is missing crucial information and highlights the empty fields. Tom is prompted by the system to fill out the mandatory fields. The form data is not saved into the database until Tom fills out the required fields. |



# UC10 ~ Customizing Sponsorship Offerings
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to create and manage custom sponsorship offerings, so that I can tailor my involvement to my needs. [#17](../issues/17) |
| **Initiating Actor** | Partner |
| **Actor’s Goal** | To be able to submit a customized sponsorship offering. |
| **Participating Actors** | The system |
| **Preconditions** | Partner has access to the website. |
| **Postconditions** | Partner will have submitted a custom partnering offer. |
| **Flows of events for main success scenario** | 1. → Partner opens the website. <br> 2. → Partner navigates to the “Partnering Options” section. <br> 3. → Partner reviews the available partnering options. <br> 4. → Partner clicks on the “Custom Offer” button. <br> 5. ← The system retrieves the custom offer form template. <br> 6. ← The system displays the dropdown form with fields for company name, logo, email, and description. <br> 7. → Partner enters the company name in the “Company Name” field. <br> 8. → Partner uploads the company logo by clicking the “Upload Logo” button and selecting a file. <br> 9. → Partner enters their email address in the “Email” field. <br> 10. → Partner describes their custom offer in the “Description” field. <br> 11. → Partner clicks the “Submit” button. <br> 12. ← The system receives the submitted form data. <br> 13. ← The system processes and stores the custom offer information in the database. <br> 14. ← The system confirms the submission and displays a success message to the partner. |
| **Alternate flow (Invalid input)** | 7.1.1 → Partner leaves the “Name” field empty. <br> 7.1.2 ← The system detects the missing required fields. <br> 7.1.3 ← The system highlights the empty fields. <br> 7.1.4 ← The system displays a message prompting the partner to complete all required fields. <br> <br> 8.1.1 → Partner selects a file with an unsupported format. <br> 8.1.2 ← The system detects the unsupported file format. <br> 8.1.3 ← The system displays an error message indicating the acceptable file formats (e.g., .jpg, .png). <br> 8.1.4 ← The system prompts the partner to upload the logo in a valid format. <br> <br> 9.1.1 → Partner leaves the “Email” field empty. <br> 9.1.2 ← The system detects the missing required fields. <br> 9.1.3 ← The system highlights the empty fields. <br> 9.1.4 ← The system displays a message prompting the partner to complete all required fields. <br> <br> 10.1.1 → Partner leaves the “Description” field empty. <br> 10.1.2 ← The system detects the missing required fields. <br> 10.1.3 ← The system highlights the empty fields. <br> 10.1.4 ← The system displays a message prompting the partner to complete all required fields. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Partner “Tom’s Cakeria” is on the “Partnering Options” section. Partner reviews the available partnering options. Partner clicks on the “Custom Offer” button. Partner fills out a “Custom Offer” form, entering “Tom’s Cakeria” in the “Name” field. Partner uploads “Tomlogo.jpg” into the “Upload Logo” section. Partner adds their email address “tom@cake.com” into the “Email” field. Partner adds a note “Hello, I am Tom, my custom offer would be that I make you 10 cakes and you put my poster at your event” into the “Description” field. <br> **Expected system state/outputs** <br> The system receives the “Custom Offer” partnering option selection and displays a fillable form for Tom. The system receives the filled partnering form, processes the data, and stores it in the database. The system shows Tom a success message. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Partner “Tom’s Cakeria” is on the “Partnering Options” section. Partner reviews the available partnering options. Partner selects the “Custom Offer” partnering option. Partner leaves the “Name” field and the “Email” field empty. <br> **Expected system state/outputs** <br> The system receives the “Custom Offer” partnering option selection and displays a fillable form for Tom. The system detects that the filled-out form is missing crucial information and highlights the empty fields. Tom is prompted by the system to fill out the mandatory fields. The form data is not saved into the database until Tom fills out the required fields. |



# UC11 ~ Purchasing Tickets
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to purchase tickets directly from the event page, so that the process is convenient. [#20](../issues/20) |
| **Initiating Actor** | Client |
| **Actor’s Goal** | To buy a ticket to the event from the event page. |
| **Participating Actors** | The System |
| **Preconditions** | The client has access to the website. |
| **Postconditions** | The client has bought a ticket to the event from the event page. |
| **Flows of events for main success scenario** | 1. → Client opens the website. <br> 2. → Client navigates to the “Buy Ticket” section. <br> 3. → Client selects the specific ticket type (e.g., Student, VIP) they are interested in. <br> 4. → Client clicks on the “Buy Ticket” button on the preferred ticket. <br> 5. ← The system retrieves the ticket purchase form. <br> 6. ← The system displays the form with fields for ticket type, quantity, email, and payment information. <br> 7. → Client enters the quantity of tickets. <br> 8. → Client enters their email in the “Email” field. <br> 9. → Client selects their preferred payment method (e.g., Swedbank, Luminor). <br> 10. → Client clicks the “Submit” button. <br> 11. ← The system processes the form and redirects the client to the selected bank’s payment gateway (e.g., Swedbank, Luminor). <br> 12. → Client is redirected to the bank’s secure payment page. <br> 13. → Client enters their banking credentials and authorizes the payment. <br> 14. ← The bank processes the payment and sends a confirmation back to the system. <br> 15. ← The system receives the payment confirmation from the bank. <br> 16. ← The system generates a ticket. <br> 17. ← The system sends a confirmation email with the ticket to the client. <br> 18. ← The system displays a confirmation message on the event page. |
| **Alternate flow (Invalid input)** | - |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> A potential attendee, James Doe, is on the main website and navigates to the “Buy Ticket” section. James selects the “Test” ticket type and clicks on the “Buy Ticket” button. James sees the ticket form, checks that the ticket type is “Test” for the price of 0€, chooses 2 tickets as the quantity, enters james@testmail.com in the “Email” field, and selects the payment method as Swedbank, then presses “Submit.” James is redirected to the payment page, enters his banking details, and receives an email with his ticket and bill. <br> **Expected system state/outputs** <br> The system receives the ticket buying request from James, displays a form to him. After James submits the form, the system redirects him to the bank’s payment gateway and Swedbank's secure payment page. After payment, the system generates a ticket, sends it to the email, and displays a confirmation message on the event page. |
| **Invalid Input Scenario tests** | - |



# UC12 ~ Accessing Event Schedule
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to view the detailed event schedule, so that I can plan my attendance effectively. [#21](../issues/21) |
| **Initiating Actor** | Client |
| **Actor’s Goal** | To be able to access the event schedule. |
| **Participating Actors** | The System |
| **Preconditions** | The client has access to the website. |
| **Postconditions** | The client has access to the event schedule and can see it. |
| **Flows of events for main success scenario** | 1. → Client opens the website. <br> 2. → Client navigates to the “Program” section. <br> 3. ← The system loads the event schedule page. <br> 4. ← The system displays the detailed event schedule, including dates, times, and descriptions of each event. |
| **Alternate flow (Invalid input)** | 3.1.1 ← The system has problems loading the page correctly. <br> 3.1.2 ← The system provides a contact link or support option for further assistance. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> A potential attendee, James Doe, is on the main website and navigates to the “Program” section. <br> **Expected system state/outputs** <br> The system loads the event schedule page. The event schedule, including all the correct dates, times, and descriptions, is visible to James. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> A potential attendee, James Doe, is on the main website and navigates to the “Program” section. <br> **Expected system state/outputs** <br> The system does not load the event schedule page correctly. The system shows a message to James telling him the contact link or support option for further assistance. |



# UC13 ~ Leaving Feedback For The Event
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to receive feedback from attendees (e.g., satisfaction, future speaker requests, rating for event organization, etc.), so that I can improve my future talks. [#14](../issues/14) <br> I want to be able to leave feedback for the event and presentations, so that I can help improve future events. [#22](../issues/22) |
| **Initiating Actor** | Client |
| **Actor’s Goal** | To be able to leave feedback for the event and presentations. |
| **Participating Actors** | The System |
| **Preconditions** | The client has access to the website and is acknowledged for the possibility to give feedback. |
| **Postconditions** | The client is able to leave feedback and the project manager can access the feedback. |
| **Flows of events for main success scenario** | 1. → Client opens the website. <br> 2. → Client clicks on the “Leave Feedback” link in the navigation menu or on the event page. <br> 3. ← The system retrieves the feedback form template. <br> 4. ← The system displays the form with fields for satisfaction rating, future speaker requests, event organization rating, and additional comments. <br> 5. → Client selects a satisfaction rating (e.g., 1-5 stars). <br> 6. → Client enters future speaker requests in the provided text field. <br> 7. → Client selects a rating for event organization. <br> 8. → Client adds any additional comments or suggestions in the text area. <br> 9. → Client clicks the “Submit” button. <br> 10. ← The system receives the submitted feedback data. <br> 11. ← The system processes and stores the feedback in the database. <br> 12. ← The system confirms the submission and displays a thank-you message to the client. |
| **Alternate flow (Invalid input)** | 9.1.1 → Client tries to submit an empty form. <br> 9.1.2 ← The system detects the missing required fields. <br> 9.1.3 ← The system highlights the empty fields. <br> 9.1.4 ← The system displays a message prompting the client to complete all required fields. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> An attendee, James Doe, is on the main website and navigates to the “Leave Feedback” section. James sees the feedback form, selects a satisfaction rating of 4 stars, enters “John Doe” as a future speaker request, selects a rating of 5 for event organization, and adds a comment “Very cool event!” in the additional comments field. James clicks the “Submit” button. <br> **Expected system state/outputs** <br> The system retrieves the feedback form, displays the form to James. After James submits the feedback, the system receives the data, processes it, and stores the feedback in the database. The system displays a thank-you message. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> An attendee, James Doe, is on the main website and navigates to the “Leave Feedback” section but submits an empty feedback form. <br> **Expected system state/outputs** <br> The system detects that the feedback form is incomplete, highlights the required fields, and prompts James to fill out the mandatory fields before submission. |



# UC14 ~ Accessing Event Analytics
| **Title** | Value |
| --- | --- |
| **Related Requirements** | I want to be able to access analytics, so that I can track event metrics such as ticket sales and attendee engagement. [#28](../issues/28) |
| **Initiating Actor** | Project Manager |
| **Actor’s Goal** | To access event analytics such as ticket sales and feedback from clients. |
| **Participating Actors** | The System |
| **Preconditions** | The project manager has access to the admin page.|
| **Postconditions** | The project manager can view and analyze event metrics such as ticket sales and attendee feedback. |
| **Flows of events for main success scenario** | 1. → Project manager opens the website. <br> 2. → Project manager logs in with their credentials. <br> 3. → Project manager clicks on the “Analytics” link in the navigation menu. <br> 4. ← The system retrieves the analytics data from the database. <br> 5. ← The system displays the analytics dashboard with various metrics. <br> 6. → Project manager selects the “Ticket Sales” tab. <br> 7. ← The system displays detailed ticket sales data, including total tickets sold, revenue generated, and sales trends over time. <br> 8. → Project manager selects the “Attendee Feedback” tab. <br> 9. ← The system displays client's feedback form answers. <br> 10. → Project manager clicks the “Export” button. <br> 11. ← The system generates a report in the selected format (e.g., PDF, Excel). <br> 12. ← The system provides a download link for the report. |
| **Alternate flow (Invalid input)** | 5.1.1 → Project manager clicks on the “Analytics” link, but the page does not load correctly. <br> 5.1.2 ← The system displays an error message indicating that the analytics cannot be loaded at this time. <br> 5.1.3 ← The system suggests contacting the developer or technical support for assistance. |
| **Acceptance test cases** | |
| **Main Success Scenario Tests** | **Initial system state/inputs** <br> Project Manager is in the Admin section and has logged in with their credentials. They navigate to the “Analytics” link. Project Manager selects the “Ticket Sales” tab from the analytics dashboard. After reviewing the “Ticket Sales” analytics, they navigate to the “Attendee Feedback” tab. Project Manager clicks the “Export” button and selects the PDF format. <br> **Expected system state/outputs** <br> The system retrieves analytics data from the database and displays various metrics. After the PM has selected the “Ticket Sales,” it displays detailed data, including total tickets sold, revenue generated, and sales trends over time. After the PM has selected the “Attendee Feedback,” it displays detailed data, including ratings, suggestions and interaction levels. After the PM clicks the “Export” button, the system generates a report in PDF format, and a download link is displayed for the report. |
| **Invalid Input Scenario tests** | **Initial system state/inputs** <br> Project Manager is in the Admin section and has logged in with their credentials. They navigate to the “Analytics” link. <br> **Expected system state/outputs** <br> The system does not load the “Analytics” link correctly; an error has occurred. The system displays an error message to the project manager, suggesting contacting the developer or technical support for assistance and provides the necessary contact information. |
