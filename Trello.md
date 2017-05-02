# Trello for Tasks
![](http://i.imgur.com/ioQw6qd.png)
Trello is a powerful tool that creates a kanban styled webpage that we can than utilize to assign tasks and track their progress in our development conveyor belt. To make sure everyone on the team is on the same page, please review this article to make sure you understand how to read and use Trello effectively. This guide has been adapted from [buildbettersoftware](http://buildbettersoftware.com/trello-for-software-development).

## Lists
Trello is organized into several lists (also referred to as swimlanes when talking about a kanban board). For the purposes of this class, we will use the following swimlanes:

**Backlog**
  * This list holds all tasks that we were assigned and are scheduled to be implemented. It's main purpose is to hold ideas that are not quite ready to be developed. Perhaps they need a little more thought or need to be broken up into multiple tasks.

**Next**
  * This list contains all the tasks that are ready to be implemented. **The order is important here.** Top-level tasks are of higher importance and should be completed first. Note that tasks may be simply assigned to avoid double-assignment.

**In Progress**
  * Once a team member starts working on a task, the card is moved to this list to publicly show everyone what's being worked on.

**Staged**
  * After work is complete, the card is moved to Staged if one or more of the following are true:
      * An approval of a leadership member is required
          * Make sure you assign one or both leadership
      * The task now is ready for another team member or sub-team
          * Make sure you assign the appropriate team and comment within the card with what is required of them.
          * After picking up a Staged card, move that card to In Progress or Next depending on if you will be working on that task.
  
**Approved**
  * Completed tasks are moved to to Approved by the approving team member who is completing the pull request from `dev` to `master`. 
  * Cards will remain here until **Travis CI** completes its build process.

**Live**
  * Cards move into this list when the **Travis CI** build completes and a member of the team verifies that the functionality is live.

## Cards
Cards should be detailed and not something simple like "verify input." The idea is to be as atomic as possible to make sure the task can be completed in a reasonable amount of time. The best card would be in "user story" form, but is not required. Here's an example:
> As a user, I want to be able to enter a phone number so that I can see if it is valid. 

User stories follow the form "As a <role>, I want <feature> so that <reason>."

## Labels
Trello has many labels by default. For simplicity, we will be using Red and Green. Red cards indicate progress being stopped due to either needing another team, or another reason. Green cards are for high priority. Labels are only as helpful as the description or comments left in the card. When adding a label, make sure you add relevant details to the card.

## Tagging Team Members
Trello by default will email users when they are tagged. Using the "@" sign, tag the team member you wish to notify to send them a message. Include a brief description of why you're tagging them as that's included in the email. Here's an example:
> @Arthur Can you approve the newest pull request? I made the changes you asked for.

## Other Trello Features
Trello supports lists, due dates, pictures, attachments, and checklists. Please make sure you are using the appropriate feature to make the card you are working on the most readable.