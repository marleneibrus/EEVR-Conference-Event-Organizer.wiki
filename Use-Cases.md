In addition to the high-level functional requirements, we have provided two of them as use case specifications.



# UC1 ~ Create and modify event details with visual agenda
| Title                                      | Value                                                                                       |
|--------------------------------------------|---------------------------------------------------------------------------------------------|
| Related Requirements                       | I want to be able to input event details into the system, so that I can organize the event schedule efficiently [#26](../issues/26)<br>I want to be able to see a visual representation of the event agenda, so that I can easily understand the flow of the event [#25](../issues/25)<br>I want to be able to update event details in real-time, so that all information is accurate [#27](../issues/27) |
| Initiating Actor                           | Project manager                                                                             |
| Actor’s Goal                               | To input event details, edit them if there’s a need for it and create a visual representation of the event agenda. |
| Participating Actors                       | None                                                                                        |
| Preconditions                              | The project manager is logged into the system.                                              |
| Postconditions                             | The event schedule is saved and can be viewed or edited later.                              |
| Flows of events for main success scenario  | 1. → Project manager navigates to the Schedule page<br>2. ← The system provides a schedule table<br>3. → Project manager inputs event details (e.g., presentation titles, times, speakers) and saves them<br>4. ← The system retrieves the information and presents visual view of the schedule that can be edited through the visual view or the table |

# UC2 ~ Submit Speaker Information 
| Title                                      | Value                                                                                       |
|--------------------------------------------|---------------------------------------------------------------------------------------------|
| Related Requirements                       | I want to be able to submit my information that’s needed for the event, so that I am well prepared [#10](../issues/10) [#31](../issues/31) [#30](../issues/30)<br>I want to be able to edit my information that is needed for the event, so that I can add or correct information [#33](../issues/33)<br>I want to be able to submit and manage my travel details, so that my logistics are handled efficiently [#12](../issues/12)|
| Initiating Actor                           | Speaker                                                                            |
| Actor’s Goal                               | To input presentation and travel details, edit them if necessary |
| Participating Actors                       | None                                                                                        |
| Preconditions                              | Speaker has signed up to the system and is logged in to the system.|
| Postconditions                             | The event schedule is saved and can be viewed or edited later.                              |
| Flows of events for main success scenario  | 1. → Speaker navigates to the Speaker Form page<br>2. ← The system provides a presentation form to be filled by the speaker<br>3. → Speaker inputs presentation details (e.g., presentation title, bio, company name, slides) and saves them<br>4. ← The system asks the speaker for confirmation<br>5. ← The system provides a travel and accommodation form to be filled by the speaker<br>6. → Speaker inputs travel and accommodation details<br>7. ← The system asks the speaker for confirmation<br>8. ← The system saves the information to the database |
