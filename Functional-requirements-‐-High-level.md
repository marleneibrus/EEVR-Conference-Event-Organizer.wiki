Here is the functionality of the product broken into a set of functional requirements with User Stories. Hopefully reading the set of high-level functional requirements will give a clear understanding of what the system will allow its users to do.

***

# As a (project) manager I want to …
## Must-have
### User Authentication
* I want to be able to log in to the system with username and password, so that I can securely access and manage event data.
  * [UC 5](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc5--authenticating-project-manager-account)
  * Issue: [#24](../issues/24)
### Program Building CMS
* I want to be able to input event details, such as presentation titles, panel discussions, breaks, lunch, dates, times, and locations into the system, so that I can organise the event schedule efficiently.
  * [UC 1](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc1--input-and-update-event-details-with-visual-agenda)
  * Issue: [#26](../issues/26)
* I want to be able to see a visual representation of the event agenda, such as a timeline view, so that I can easily understand the flow of the event.
  * [UC 1](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc1--event-schedule-input-and-visualization)
  * Issue: [#25](../issues/25)
### Dynamic Information Management
* I want to be able to update event details, such as schedule time or changes to the event (e.g. delays, cancellations), in real-time, so that all information is accurate.
  * [UC 1](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc1--event-schedule-input-and-visualization)
  * Issue: [#27](../issues/27)

## Should-have
### AI-based Content Generation
* I want to be able to automatically generate content for social media, such as caption for a post, so that I can enhance marketing with minimal effort.
  * [UC 6](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc6--generating-content-for-social-media-with-ai)
  * Issue: [#23](../issues/23)

## Could-have
### Analytics
* I want to be able to access analytics, so that I can track event metrics such as ticket sales and attendee engagement.
  * [UC 14](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc14--accessing-event-analytics)
  * Issue: [#28](../issues/28)
### Automated Speaker Scheduling
* I want to be able to automatically schedule speakers based on their availability and preferences, so that I can save time.
  * UC N/A
  * Issue: [#32](../issues/32)

## Won't have
* I do not need built-in messaging tools for communicating with speakers or partners, so that we can focus on other core functionalities.
  * UC N/A
  * Issue: N/A

***

# As a speaker I want to ...
## Must-have
### Account Creation
* I want to be able to sign up to the system using third-party platforms (Google, Facebook, etc), so that I can securely access and manage my data.
  * [UC 3](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc3--signing-up-speaker-account)
  * Issue: [#44](../issues/44)
### User Authentication
* I want to be able to log in to the system, so that I can securely access and manage my data.
  * [UC 4](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc4--logging-into-speaker-account)
  * Issue: [#19](../issues/19)
### Submitting information
* I want to be able to submit my information that’s needed for the event, such as name, photo, presentation details and social media links, so that I am well prepared.
  * [UC 2](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc2--submit-speaker-information)
  * Issue: [#10](../issues/10) [#31](../issues/31) [#30](../issues/30)
* I want to be able to submit my travel details (e.g., arrival dates, accommodation etc.), so that my logistics are handled efficiently.
  * [UC 2](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc2--submit-speaker-information)
  * Issue: [#12](../issues/12)
### Dynamic Information Management
* I want to be able to edit my information that is needed for the event, such as photo, presentation details and social media links, so that I can add or correct information.
  * [UC 2](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc2--submit-speaker-information)
  * Issue: [#33](../issues/33)

## Should-have
### Notifications for changes
* I want to be able to get notified if there are any changes made in the schedule that affect me (e.g., speaker's presentation time is changed), so that I can be well prepared.
  * [UC 7](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc7--notifying-speaker-when-schedule-changes)
  * Issue: [#13](../issues/13)
### Reminders for missing information
* I want to be able to get reminded to submit necessary information before the event, such as presentation details, so that I can easily access them at the event.
  * [UC 8](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc8--notifying-the-speaker-if-the-form-isnt-fulfilled)
  * Issue: [#48](../issues/48)

## Could-have
### Receiving feedback
* I want to be able to receive feedback from attendees (e.g., satisfaction, future speaker requests, rating for event organization etc.), so that I can improve my future talks.
  * [UC 13](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc13--leaving-feedback-for-the-event)
  * Issue: [#14](../issues/14)
### Generating a social media post
* I want to be able to automatically generate content for social media, such as caption for a post, so that I can promote my presentation with minimal effort.
  * [UC 6](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc6--generating-content-for-social-media-with-ai)
  * Issue: [#23](../issues/23)

## Won't-have
* I do not want the system to ask me repetitive questions about my information, so that I can fill in my information quicker.
  * UC N/A
  * Issue: N/A

***

# As a partner I want to ...
## Must-have
### Submitting details
* I want to be able to submit partnership details, so that my involvement is clearly defined and visible.
  * [UC 9](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc9--managing-partnership-options)
  * Issue: [#18](../issues/18)
### Choosing partnering options
* I want to be able to choose from different partnering options for the event, so that I can select the best fit for my needs and budget.
  * [UC 9](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc9--managing-partnership-options)
  * Issue: [#16](../issues/16) [#35](../issues/35) [#36](../issues/36)

## Should-have
### Visualise Differences in Partnering Options
* I want to be able to see the differences between different partnering options for the event, so that I can understand the differences in pricing and benefits of each partnering option.
  * [UC 9](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc9--managing-partnership-options)
  * Issue: [#37](../issues/37)

## Could-have
### Custom sponsorship offerings
* I want to be able to create and manage custom sponsorship offerings, so that I can tailor my involvement to my needs.
  * [UC 10](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc10--customizing-sponsorship-offerings)
  * Issue: [#17](../issues/17)
## Won't-have
* I do not need the platform to handle direct sales of my products, so that we can focus on sponsorship visibility.
  * UC N/A
  * Issue: N/A

***

# As a client (event attendee) I want to ...
## Must-have
### Purchasing tickets
I want to be able to purchase tickets directly from the event page, so that the process is convenient.
  * [UC 11](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc11--purchasing-tickets)
  * Issue: [#20](../issues/20)

## Should-have
### Accessing event schedule
* I want to be able to view the detailed event schedule, so that I can plan my attendance effectively.
  * [UC 12](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc12--accessing-event-schedule)
  * Issue: [#21](../issues/21)

## Could-have
### Leaving feedback
* I want to be able to leave feedback for the event and presentations, so that I can help improve future events.
  * [UC 13](https://github.com/ElisVingisar/EEVR-Conference-Event-Organizer/wiki/Use-Cases#uc13--leaving-feedback-for-the-event)
  * Issue: [#22](../issues/22)

## Won't-have
* I do not need the platform to send me notifications while browsing, so that I can focus on the content of the application.
  * UC N/A
  * Issue: N/A




