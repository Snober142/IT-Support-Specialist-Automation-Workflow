# IT-Support-Specialist-Automation-Workflow (Zapier + Trello)


A small self-directed lab that turns an inbound support email into a ticket on a Trello board, so issues are visible and can be picked up and resolved quickly.


**How it works**


**Workflow 1: Ticket intake (Email to Trello)**

**Trigger**: A new support email arrives in Gmail and is used as the ticket (Gmail: New inbound email).
**Action**: Zapier sends the issue to a Trello board. The subject becomes the title, and the sender and message go into the description.
**Tracking**: The ticket moves across the board lists as it is worked: TO-DO, In-Progress, Done.



**Workflow 2: Client response (Google Docs to Gmail)**



**Trigger:** The ticket response document is updated in Google Docs.
**Action:** Zapier sends an email through Gmail to the client, with the document title as the subject (for example Email issue response).

Together the two workflows cover the basic ticket lifecycle: intake, tracking and replying to the client.


**Board structure**


**List	Purpose**


TO-DO	Tickets created automatically from emails


In-Progress	Tickets being worked on


Done	Resolved tickets, with a short resolution note


Labels show the ticket type (for example Email issue, Internet connection check) and priority (Priority: High), and dates show when work started.


**What I learned**  


Connecting two apps with a trigger and an action in Zapier


Structuring a simple ticket workflow (intake, in progress, resolved)


Why consistent ticket details (subject, sender, description) make support faster


**Ideas to extend it**


Send an automatic acknowledgement email to the requester


Add priority labels based on keywords in the subject


Post a notification to a chat channel when a high-priority ticket arrives
