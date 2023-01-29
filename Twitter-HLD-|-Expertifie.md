#### Functional Requirement
* Create Profile - User
* Update Profile - User
* Login into the account
* Post a tweet
* React on a tweet (Like, Comment)
* Follow other users
* Fetch the latest tweets for the user - Feed generation

#### Non-Functional Requirement
* Low latency - within a second
* Availability - High
* Consistency - Eventual Consistency should be fine
  - More preference should be given to Availability over consistency
* Reliability
  - DDoS (Distributed Denial of Services)
    - Block the IP from which you have received more than X no of requests within a time window
  - System should be highly available
  - Right checks for authentication and authorization in the system
  - Data transfer should be secure - Request and response should be encrypted
  - Backup to retrieve data for disaster recovery
* Estimations
  - QPS - for a second
    - Read QPS 
    - Write QPS 
  - Capacity - at least an year