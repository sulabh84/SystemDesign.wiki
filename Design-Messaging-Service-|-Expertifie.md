#### Assignment
* Instagram Design
* URL Shortener Design (Tiny URL)

#### Functional Requirements
* Chat messaging between 2 users
* group chat (Out of scope)
* Check the status of the User (Online, last seen time)
* Check the status of the message (Sent, Delivered, Seen)
* Fetch the previous messages
* Delete the message on the chat (Delete for yourself, everyone)
* Share media

#### Non-Functional Requirements
* High Availability
* High Consistency (Eventual Consistency)
  - Trade off consistency of availability (if system is offline then message should sync once system is up)
* Low latency -> almost real time experience when the messages are sent
* Reliability
  - messages should be e2e encrypted
  - Retrieve previous messages/chats

#### Estimations
* Assumptions
  - Total 500M Users
  - 100M active users per day
  - 20 msgs on an avg sent by a user to other user
  - Avg length of a message -> 100 characters
  - 2 bytes per character
* QPS
  - Read QPS - Write QPS - Almost same
  - 100M * 20 messages per day
    - 100 * 10^6 * 20 / 86400
    - 2 * 10^9 / 10^5
    - 20000 Reads
    - 20000 Writes 
* Capacity planning

