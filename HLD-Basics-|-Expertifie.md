#### Four major parts of HLD
* Requirement gathering 
* * Functional requirements
* * Non-functional requirements - Consistency, Availability, Latency, Reliability, Serviceability, Manageability, Security, Scalability 
* Estimation
* * Assumptions - like load on the system
* * QPS (Query per second) planning - Read QPS, Write QPS 
* * Capacity planning - amount of cache or memory needed
* Detailed design and architecture
* * Apis
* * Database -> SQL or NoSQL
* * Tables in the database - Indexing
* * High level architecture
* * Load balancing
* * Sharding
* * Replication
* * Caching
* * Authentication / Authorization
* * Client server connection
* * CAP Theorem 
* Dashboards, Monitoring, Alerting and Maintenance
