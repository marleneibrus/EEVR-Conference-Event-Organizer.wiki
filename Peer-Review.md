Here is the peer review for team A5 - Interactive Environment for Online Exhibitions. The feedback is based on the end result of the 3rd iteration of the project.

***
## Code Review

The project is nicely structured and even though there are not many comments in the code, it is still relatively easy to read and understand.

### Bugs

When navigating on the pages (e.g when opening an existing exhibition, publishing a draft or even just visiting the dashboard page) then in the bash occurs the next error:

`⨯ src\hooks\useExhibitionIdFromParams.ts (16:11) @ useExhibitionIdFromParams`

 `⨯ Error: The exhibition ID is not a valid number.`

    `at useExhibitionIdFromParams (./src/hooks/useExhibitionIdFromParams.ts:16:15)`

    `at ExhibitionViewPage ([exhibitionId]/page.tsx:26:107)`

`digest: "2946580393"`

  `14 |`

  `15 |   if (isNaN(exhibitionId)) {`

`> 16 |     throw new Error("The exhibition ID is not a valid number.");`

     `|           ^`

  `17 |   }`

  `18 |`

  `19 |   return exhibitionId;`

 `GET /favicon.ico 500 in 176ms`


The issue arises because 
1) static file requests (e.g., /favicon.ico) are interpreted as exhibitionId and 
2) routes without the exhibitionId parameter result in undefined or invalid values.
Although we were able to open the existing exhibitions, this leads to the provided error and can disrupt navigation in the future.


***
## Installation Test

Installation and deployment process based on the instructions given in the README file for local deployment went rather smoothly. We did not encounter any major issues that we could not solve ourselves. However, the instructions could benefit from explicitly mentioning the need for Docker to ensure that users set up their Docker environment beforehand, making the overall deployment process more efficient. For example, one issue is not having the docker daemon running, which happened to us. Aside from this, all other necessary steps for local development were clearly described and easy to follow.

***
## Acceptance Test

The features we are testing were chosen based on the User Story issues that were closed by Iteration 3. Related requirements only include Functional Requirements, not Non-Functional requirements. The Test case IDs were chosen after the project’s own Test Case ID system, for better understanding.

| Test Case ID | Related Requirements                     | Initial System State/Inputs                                                                                                                                                          | Expected System State                                                                                                                                                                      | Actual Result                                                                                                                                                                                                                                                | Fix?           | Result After Fix |
|--------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|------------------|
| TC-1         | US-5, US-8, US-9, US-12, US-15, US-19, US-20 | User clicks on “Create new Exhibition” on the “Dashboard” page, filling the fields for the name, description, and cover image, clicks on “Create”.                                     | Newly created exhibition is saved, appears on the “Dashboard” page.                                                                                                                       | Created exhibition appears on the “Dashboard” page after creating the exhibition.                                                                                                                                    | Not needed.    | Not needed.      |
| TC-2         | US-1, US-2                              | All exhibitions (at least 1 existing exhibition) are available from the “All exhibitions” page, visitor clicks on an exhibition, interacts with the exhibition’s interactive elements. | Selected exhibition opens with all its content, interacting with the elements responds appropriately.                                                                                      | Selected exhibition opens correctly with all its information and interactive components.                                                                                                                             | Not needed.    | Not needed.      |
| TC-3         | US-6                                    | User is logged in as the librarian, at least one exhibition exists in the database, librarian clicks on the gear icon of the exhibition, selects “Delete Exhibition” and confirms with “OK”. | Confirmation message is displayed, upon confirmation the exhibition is removed from the system.                                                                                          | The login button doesn’t work, neither does it work with accessing it by http://localhost:3000/login since there is an unhandled runtime error. Other actions work despite the error.                                                                      | Validate and extract the `exhibitionId` to avoid unnecessary errors. | -                |
| TC-4         | US-7                                    | “Dashboard” page is open, has at least one exhibition, the Librarian clicks on the gear of that exhibition and clicks “Archive”, confirms by clicking “Yes, continue”.                 | After displaying confirmation window and getting confirmation, a success message is displayed and the exhibition is not in the “Dashboard” page anymore but is in the “Archive” page.      | After archiving an exhibition from the dashboard, it showed a confirmation message and a success message. **Additional observations:** The confirmation content is currently “confirmArchive”.                                                     | Not needed.    | Not needed.      |
| TC-5         | US-8, US-9, US-11, US-20                | “Dashboard” page is open, has at least one exhibition, the Librarian clicks on the gear of that exhibition and clicks “Edit Exhibition”, makes changes to the content and clicks “Publish”. | The information for that exhibition is changed, and changes are displayed correctly.                                                                                                     | The edits made for the exhibition are displayed correctly after publishing. **Additional observations:** The opened exhibition's name in the editor wasn’t its set title but “Exhibition” with its ID, e.g., “Exhibition 2”.                                                            | Not needed.    | Not needed.      |
| TC-6         | US-14                                   | “All Exhibitions” tab is open and it has at least one existing exhibition, visitor clicks on the search bar and enters a query consisting of a string that matches at least one exhibition. | All exhibitions that match the query string are displayed.                                                                                                                               | When searching for an exhibition that exists on the page “All exhibitions” from search, it appears. When searching for an exhibition that doesn’t exist, no exhibitions are shown.                                       | Not needed.    | Not needed.      |
|              |                                          | “All Exhibitions” tab is open and it has at least one existing exhibition, visitor clicks on the search bar and enters a query consisting of a string not included in any exhibitions. | No exhibitions are displayed, because the string does not match any existing exhibition.                                                                                                | When searching for an exhibition that exists on the page “All exhibitions” from search, it appears. When searching for something that doesn’t exist, no exhibitions are shown.                                       | Not needed.    | Not needed.      |
| TC-8         | US-17                                   | The editor for an exhibition is open, the Librarian clicks on “Create quiz”, adds quiz questions and answers.                                                                         | A new quiz is created for the exhibition.                                                                                                                                                 | A quiz is created. **Additional observations:** There is no shortcut for getting back to the editor.                                                                                                                                                                                     | Not needed.    | Not needed.      |
| TC-9         | US-33                                   | The editor for an exhibition with an image is open, the Librarian clicks on an element (image) and drags its borders.                                                                 | The image is resized according to the input.                                                                                                                                              | When trying to resize an image in an exhibition editor, it can be resized to be bigger or smaller.                                                                                                          | Not needed.    | Not needed.      |
|              |                                          | The editor for an exhibition with an image is open, the Librarian clicks on an element (image) and drags its borders beyond the maximum allowed size.                                   | The resizing of the image is limited and the system does not allow resizing beyond the maximum allowed size.                                                                             | When trying to resize an image in an exhibition editor, it cannot be made bigger than its maximum allowed size.                                                                                                          | Not needed.    | Not needed.      |
| TC-10        | US-34                                   | The editor for an exhibition is open, the Librarian selects text size/color/font/alignment parameters and writes something in the text field.                                           | The written text is displayed with the correct selected text size, color, font and alignment.                                                                                            | When editing an exhibition and selecting a style for a text, the text appears with the previously set style.                                                                                                                                                | Not needed.    | Not needed.      |
| TC-11        | US-18                                   | The environment is open, user clicks on a language button in the top navbar, switching from ENG to EST, and then back from EST to ENG.                                                 | Each time the language is switched to EST, all text in the environment turns to Estonian. Each time the language is switched to ENG, all text in the environment turns to English.        | When the language is changed, the content on the webpage’s elements changes accordingly to the chosen language.                                                                                                                                              | Not needed.    | Not needed.      |
| TC-14        | US-25                                   | The editor is open for an exhibition, the Librarian clicks on “Add audio”, drops a valid audio file in the window.                                                                     | Playable audio is added to the exhibition’s element.                                                                                                                                      | Playable audio can be added to the exhibition.                                                                                                                                                           | Not needed.    | Not needed.      |
|              |                                          | The editor is open for an exhibition, the Librarian clicks on “Add audio”, drops a non-audio file in the window.                                                                       | The system displays an error message because the Librarian did not upload a valid audio file. The file is not added to the exhibition.                                                   | There is no option to choose a non-audio file.                                                                                                                                                           | Not needed.    | Not needed.      |


