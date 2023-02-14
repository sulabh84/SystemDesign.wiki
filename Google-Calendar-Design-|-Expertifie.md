#### Functional Requirement
* Create an event on the calendar
* Send invite to the users for meeting event
* Look other calendars if they are shared with you or publicly available
* Cancel the meeting
* Modify meeting details and time
* Send notification before at time of the scheduling the meeting, 15 mins before the meeting and 1 min before the meeting -> event creation/Updation
* Send a single notification on meeting cancellation
* Display Holidays on the Calendar -> Good to have

#### Non Functional Requirements
* High Availability (achieve 99999)
* Eventually Consistent with in few seconds
* Latency -> Low Latency
* Reliability -> Maintain Calendar meetings for all the users

#### Estimations
* Assumptions
  - 100M - DAU (Daily active users)
  - 1B Users in total
  - on an avg, user will schedule 2 meetings in a day
  - on an avg, user will receive 4 meetings in a day
* Capacity
  - Users 
    - Every row in the user table take around 1000 bytes 
    - 1*10^9*1000
    - 10^12 bytes = 1 TB
  - Calendar Invites
    - 300 bytes of data to be stored for every invite
    - 100M * 2 * 300 * 365
    - 200M * 300 * 400
    - 24 * 10^12
    - 24 TB
* QPS
  - Read Apis
  - Write Apis

#### Detailed Design
APIs
* RegisterUser(UserProfile) -> Write
* LoginUser(UserName, Password)  -> Read
* CreateEvent(EventDetails) -> Write
* UpdateEvent(EventDetails, UpdateType) -> Write
* GetUserCalendar(UserId or EmailId) -> Read
* GetMeetingDetails(MeetingId)  -> Read
