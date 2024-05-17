Our team's working agreement can be accessed by the download link below:

[Capstone_Working_Agreement.pdf](uploads/0656cb3a7ad17e73bf6047281e8204c5/Capstone_Working_Agreement__1_.pdf)

The formatting in the .pdf significantly improves the readability of our working agreement - however, if you are unable to access the download link, you can read the agreement below.


# Preface
This document serves as a written agreement and understanding between team members concerning guidelines, expectations, and responsibilities with regards to the aforementioned project. It was written and finalized via collaboration through all four team members.

First, we define the different members involved in the project and each person’s respective role title and associated duties. Then, we define general logistics for the team, including, but not limited to, availability and meeting schedules, and communication expectations and selected channels. Next, we approach the workflow process, including usage of the board, user story and feature set expectations, and the team definition of “done”. Then, we address the repository and branching/merging guidelines, code organization and expected quality, and the submission and approval process. After addressing conflict resolution and escalation processes,we finish with a brief synopsis of how we will implement Scrum methodologies into our project.



# Team Definition and Roles
The following table lists each team member, their role title, and associated duties:

| Name          | Role           | Duties                                                                                                           |
| ------------- | --------------- | ---------------------------------------------------------------------------------------------------------------- |
| Daniel Tai    | Product Owner  | Responsible for managing and updating overall product backlog                                                |
|               |                | Responsible for managing and updating bi-weekly sprint backlog                                                |
|               |                | Act as the point person for communication with the client                                                    |
|               |                | Act as the representative of the client during course advisor meetings                                      |
|               |                | Notify team in case of scheduling changes pertaining to meetings or sprint priorities                         |
|               |                | Ensure documentation in wiki is organized and accessible for a variety of needs                               |
|               |                | Lead (or delegate leading duties) for both client and advisor meetings                                        |
|               |                | Ensure the board is up-to-date and organized, and accurately visualizes the current standing of the team’s work with relation to the sprint, as well as overall project progress |
| Ayo Obisesan  | Scrum Master   | Acts as the point person for communication with the course advisor                                             |
|               |                | Enforce Scrum standards throughout all facets of the project as appropriate                                   |
|               |                | Ensures proper communication standards are being achieved throughout the team                                  |
|               |                | Assist in leading (or delegate leading duties) for both client and advisor meetings                             |
|               |                | Assist the product owner to ensure the board is up-to-date and fully functional                                |
| Neal Wolfram  | Developer      | Take on, develop, and finish feature sets and their associated user stories that are part of the designated sprint backlog |
|               |                | Create and update proper documentation in relation to associated work                                           |
|               |                | Update the team workboard with finished work as needed                                                          |
| Jaden Zaleski | Developer      | Take on, develop, and finish feature sets and their associated user stories that are part of the designated sprint backlog |
|               |                | Create and update proper documentation in relation to associated work                                           |
|               |                | Update the team workboard with finished work as needed                                                          |



# General Logistics
### Availability
Generally, team members should strive to be at all in-person meetings, if possible. With secondary meetings, the Product Owner & Scrum Master should at the minimum be present if possible, but the whole team is welcome to participate as well if available.


### Meeting Schedule (Subject To Change)
**Client Meeting:** Bi-weekly, Tuesdays from 9:15-9:45 AM.   
**Location:** Benton 205B.   
**Attendees:** Dr. Ferrenberg, Prof. Borror, Capstone Team.   
**Objectives:**
- Give updates on sprint backlog progress
- Update product and sprint backlogs as needed for the future
- Clear any communication gaps that exist
- Live Demonstrations (as available)

**Advisor Meeting:** Bi-weekly, Thursdays from 9:00-9:45 AM.  
**Location:** Benton 015 or Virtual.   
**Attendees:** Prof. Stahr, Capstone Team.  
**Objectives:**
- Demonstrate most recent sprint progress
- Provide live demo of working software
- Work through Scrum semantics and concerns
- Address team concerns as needed   

**Team Work Meeting:** Weekly, Fridays from 8:45-10:00 AM.     
**Location:** Armstrong Student Center, exact study room varies by week.   
**Attendees:** Capstone Team.   
**Objectives:**
- Address concerns from the previous sprint
- Track progress updates as a team
- Meet to discuss complex bugs and fices
- Ensure team expectations are being kept  


### Communication Expectations
For general communications, we will use our team’s texting group chat or direct messages as needed. The general aim will be to respond as quickly as possible, ideally within 12-24 hours at the very latest.

For code/user-story related communications, we will use GitLab channels. It is okay to text the team to let someone know you have posted an update/message/question on the GitLab repository, but all project-related content should remain in GitLab for documentation purposes. 

To communicate with our advisor (Prof. Stahr), we will use WebEx Teams (either via video call or through the chatting platform). To communicate with our clients (Dr. Ferrenberg and Prof. Borror), we will use school emails. When communicating with either the advisor or the clients, please generally include all team members to ensure everyone is on the same page and is able to receive the same information. 



# Workflow Process
### Board Usage and Expectations
- The GitLab board work will be centralized in two main working boards: the sprint board and an overall cumulative board. Supporting diagrams will be provided, and will likely be placed in the wiki (this may be subject to change). 
- Board accuracy is paramount. Each team member should do their best to ensure that it is up-to-date as they make progress on different stories throughout the sprint.
- When an important change is made to the board that is significant enough that it warrants immediate attention from the team, a message should be sent out to ensure that all team members are aware of the change. 


### User Story and Feature Set Expectations
When creating a user story, we will have a general template to ensure consistency in our product documentation and items on our board. User stories should have at least the following components:  

- **Brief Contextual Description:** A brief statement providing context related to the purpose of the user story.   
- **Problem Statement:** Define the problem that the user story is addressing. Include examples where appropriate.   
- **Acceptance Criteria:** Define the end result in which the user story will be finished and thus marked as “complete”. The acceptance criteria, along with the problem statement, work collectively with each other to define the scope of the user story.  
- **Point Value/Time Assignment:** An estimation of how long the team expects it to take for the user story to reach the defined completion point. 

Point (or weight) assignments are a complicated art, but generally we’ll be using the following system - a weight of:
- 1-2 → Usually a simple task that can be done within 2-3 hours.
- 3-4 → Likely the standard user story - an average-sized feature for our project.
- 5-7 → User stories that are more complex and may require multiple days of work.
- 8-10 → User stories for the current sprint that are the most complex, may require multiple team members to be completed, and will likely last for a significant portion of the sprint.


### Team Definition of “Done”
Our team's definition of done is a comprehensive checklist to ensure that each development task reaches a state of completion that aligns with our own standards and our client’s expectations. Achieving a consensus among all team members is a crucial aspect of our definition of done. The main points we focus on are listed below:
- Quality, readability, and maintainability of our code base. This includes proper testing procedures, integrity, and compliance with general standards.
- User documentation should be up-to-date and comprehensive to the point it can be understood by the appropriate audience. 
- Merging the finished user story’s code into the main branch - this indicates the code has passed through the testing protocols we have in place.
- Security of our code - we will seek to eliminate potential vulnerabilities in dealing with code that utilizes external resources or technologies (such as API calls).



# Repository and Code Guidelines

### Branching and Merging Guidelines
For our project, we will employ two “primary” branches that will represent our cumulative progress throughout the school year. These will be the “master” and the “develop” branches:
- The “master” branch will serve as the live environment branch (which will be accessible to the client). There will likely be version releases merged into this branch towards the end of each sprint.
- The “develop” branch will serve as the live development branch for the team. As priorities/certain deliverables are completed in their own respective branches, they will be merged into the “develop” branch when marked as “done” by the team. This branch is also where team members will pull code from when creating a new branch.

New branches can be created whenever a team member is starting a user story, or if a defect/bug is being addressed. Branches should be configured correctly when being initially created, to avoid conflicts or issues with the primary branches in the feature.

When creating a branch, the naming convention is as follows:

[Work Type][Number]/[User Story Title]

Examples:   
US485742/Added-dropdown-features-to-route-detail-user-input-form    
DE234812/Fixed-issue-where-dates-would-auto-populate-incorrectly

- **Work Type:** User Story (US), Defect (DE)
- **Number:** Used to differentiate between branches with the same work type (may be auto-generated by GitLab)
- **User Story Title:** A descriptive but concise title that details what was being worked on inside this branch. 

When merging branches, it is important to ensure the code being submitted has been reviewed by at least one other team member. We will be using a merge request template in GitLab as a basic checklist to ensure that some preliminary checks are passed.


### Code Organization and Expected Quality
Code will be separated via folders in our codebase based on its needed dependencies and functions. 

**Generally, when coding, we will be shooting to meet the following standards:**
- We will strive to reduce repeated/inefficient code as much as possible. 
   - Helper methods should be used to eliminate code redundancy.
- Comments should be provided where appropriate to increase readability. Documentation standards, such as Javadoc, should be used as needed. 
- Variable names should be concise and should provide some context as to why they were created/where and how they are being used.
- Method names should be concise while also offering a brief insight or hint as to what functionality they perform. 
   - At this point we won’t be setting limitations on how many lines a method can be, but all team members should strive to make methods have a reasonable size. As an example, a file parsing method that has 200 lines should be called into question for how efficient it is and how concise/redundant the nature of the code is.
- When creating a new file to place code into, the file name should be indicative of what the code inside it does. This will help in future navigation of our codebase, which will get presumably large as time goes on.




# Conflict Escalation and Resolution
**Definition of Conflict:** We define a conflict as any disagreement, misunderstanding, or dispute that hinders the progress of our project, causes tension within the team, impacts the quality of our work, or goes against our defined agreement.


### Informal Conflict Resolution: 
1. Self-Resolution: Team members involved in a conflict should attempt to resolve it amongst themselves through a one-on-one conversation. 
2. Peer Mediation: If self-resolution is unsuccessful, involve a neutral peer team member to mediate the discussion and help find a solution. 
3. Team Discussion: If the conflict persists, bring the issue to the entire team during a team meeting to discuss openly and collaboratively find a resolution.   
### Formal Conflict Resolution: 
If informal resolution attempts fail, escalate the matter to the project supervisor and seek guidance and mediation from the project supervisor to facilitate a resolution. 
### Resolution Documentation: 
1. Document the resolution and any agreed-upon actions in writing. 
2. Ensure that all team members involved sign off on the resolution document as a commitment to follow through.  
### Review and Reconciliation: 
1. Periodically review the progress of the resolution and assess whether any further actions are required. 
2. Encourage reconciliation among team members to rebuild trust and maintain a positive working relationship. 
### Continuous Improvement: 
1. Learn from conflicts and use them as opportunities for growth and improvement.
2. Regularly assess and update this Conflict Escalation and Resolution Procedure as needed.



# Scrum Events & Implementation Details

The general Scrum framework and its associated methodologies will be implemented in our project through a variety of methods. The layout below provides a brief synopsis on how we plan to implement Scrum in relation to our project:

## “Daily” Standups
- As it stands, it is not realistic for our team to host a daily standup, especially with the nature of this project. However, we will give regular updates as appropriate in our team’s group chat, pertaining to work that needs to be accomplished, general updates, and any questions or concerns we may have. 
- These updates are not constrained to a specific time of the day. 

## Sprint Planning
- Occurs from the start of the sprint to around two days after we have met with the client (our client meetings happen the Tuesday immediately after the Sprint starts). 
- Selects and defines the user stories that will be worked on by the team during that sprint. 
   - Defining a user story involves writing out problem statements and acceptance criteria for our user stories, and adding appropriate categorizations, such as weight, assignees, sprint associations, and labels.

## Sprint Review
- Occurs primarily during the client meetings, when we review what was accomplished in the recently completed sprint, demonstrate progress to the client, and discuss expectations, questions, or concerns. 
   - The sprint review may be referenced briefly during the advisor meetings in the academia context, but it is not technically one of our central foci during that meeting specifically.
- As it stands, we have limited time to get through details of how we accomplished each user story in the sprint backlog - so there will be a heavy emphasis on live demonstrations to accomplish this.

## Sprint Retrospective
- Occurs bi-weekly during our team-only meetings.
- We’ll discuss sprint proceedings and figure out what adjustments we can make going into future sprints to improve the team’s work efficiency and morale.