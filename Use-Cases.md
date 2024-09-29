In addition to the high-level functional requirements, we have provided two of them as use case specifications.



# UC1 ~ Event schedule input and visualization
| Title                                      | Value                                                                                       |
|--------------------------------------------|---------------------------------------------------------------------------------------------|
| Related Requirements                       | I want to be able to input event details into the system, so that I can organize the event schedule efficiently [#26](../issues/26)<br>I want to be able to see a visual representation of the event agenda, so that I can easily understand the flow of the event [#25](../issues/25)<br>I want to be able to update event details in real-time, so that all information is accurate [#27](../issues/27) |
| Initiating Actor                           | Project manager                                                                             |
| Actor’s Goal                               | To input event details, edit them if there’s a need for it and create a visual representation of the event agenda. |
| Participating Actors                       | None                                                                                        |
| Preconditions                              | The project manager is logged into the system.                                              |
| Postconditions                             | The event schedule is saved and can be viewed or edited later.                              |
| Flows of events for main success scenario  | 1. → Project manager navigates to the Schedule page<br>2. ← The system provides a schedule table<br>3. → Project manager inputs event details (e.g., presentation titles, times, speakers) and saves them<br>4. ← The system retrieves the information and presents visual view of the schedule that can be edited through the visual view or the table |
