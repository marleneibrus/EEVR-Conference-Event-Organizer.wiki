Here is a list of the most important non-functional requirements in the form of user stories. Hopefully reading the requirements gives a clear understanding of how we are going to measure whether the system satisfies a given requirement. The non-functional requirements also include the initial architectural choices, listing what technologies we are going to use for our project.

<br>

## Must-have

#### System Availability (Uptime)
As a user, I want the platform to be available at least 99.9% of the time, so that event planning and speaker submissions are never interrupted.
<br>
Issue: [#49](../issues/49)

#### Response Time
As a user, I want each page to load within 2 seconds on average, so that users don’t experience delays when accessing information.
<br>
Issue: [#50](../issues/50)

#### Browser Compatibility
As a user, I want the platform to be compatible with all major browsers (Chrome, Firefox, Edge, Safari), so that users can access it from any modern web browser without issues.
<br>
Issue: [#51](../issues/51)

#### Responsive Design
As a user, I want the platform to be responsive, so that it can provide an optimal experience.
<br>
Issue: [#52](../issues/52)

#### Integration with Third-Party Tools
As a user, I want the platform to integrate seamlessly with third-party tools like AI-based content generators, social media platforms, and ticket-sale systems, so that I can manage event-related tasks efficiently without needing additional platforms.
<br>
Issue: [#53](../issues/53)

#### Data Privacy
As a user, I want all third-party integrations and personal data submissions to comply with the latest security and privacy standards, including GDPR and relevant regulations, so that we can protect sensitive user information, minimize legal risks, and ensure a secure and trustworthy platform for all users.
<br>
Issue: [#54](../issues/54)

<br>

## Should-have

#### Error Handling
As a user, I want the system to provide meaningful error messages, so that I can understand what went wrong and how to correct it.
<br>
Issue: [#55](../issues/55)

## Could-have

#### Mobile Accessibility
As a user, I want the platform to be accessible and fully functional on mobile devices, so that I can effectively use the platform on the go, regardless of the device I am using.
<br>
Issue: [#52](../issues/52)

<br>

## Won’t-have

#### Offline Access
As a user, I do not need offline access to the platform, so that we can ensure that all functionalities rely on real-time data and updates.
<br>
Issue: N/A

#### Direct Messaging Features
As a user, I do not need built-in messaging tools for communication between speakers and organizers, so that we can focus on core functionalities instead of managing additional communication channels.
<br>
Issue: N/A

<br>

### Initial Architectural Choices
- **Frontend**: Next.js, typescript, tailwind css
- **Backend**: Node.js, typescript
- **Database**: MongoDB, Prisma
- **Testing**: Cypress
- **Hosting**: Veebimajutus.
- **Authentication**: OAuth 2.0 with JWT (JSON Web Tokens).