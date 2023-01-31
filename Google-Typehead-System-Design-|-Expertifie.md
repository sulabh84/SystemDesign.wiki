#### Overview
* Search Bar -> User is typing few characters, you should be able to return top 10 suggestions to the user for the typed char. 
* Suggestion to be returned should have the maximum frequency in your table

#### Functional Requirements (5-7 minutes)
* Should be able to return top 10 suggestions
* Update frequency of the word which has been searched
* Here we are considering only words and not the sentences (Assumption)
* Wait for another 500ms before you return the next result
* Spells checks are not required (Out of scope)
* Customized suggestion (Out of scope)
* Region Specific search (Out of scope)
* Only digits and alphabets have to be considered
* Multiple languages

#### Non-Functional Requirements 
* Latency -> low approx 10ms
* Availability -> High Availability (5 9's)
* Consistency -> Not required immediately but the system should be eventually consistent
* Reliability
  - System should be reliable in the sense that it doesn't capture user specific information
  - Best suggestions are returned from the system
  - Security layers are in-place
  - Rate limiter

#### Estimations (5-7 Minutes)
* Assumptions
  - Approx 100M word search per day
  - 0.001% of the words being searched are new into the system
* QPS 
  - Assumptions
    - Avg size of the word is 7-8 characters
  - Read QPS 
    - 3*100 * 10^6 (Per day) / 24 * 60 * 60 (86400)
    - 3*10^8/10^5
    - 3*10^3 = 3*

#### Detailed design (30-35 mins)
* Apis
  - Read API -> User is waiting for the result
    - Get request
    - getSuggestions(char[] prefix)
      - return top 10 suggestions
    - System is read heavy system and should optimize for returning the results asap. Return Top 10 suggestions
  - Update API -> user is not waiting for the result
    - Post Request
    - updateFreqForPost(char[] word)
  - write can be slower as well because user really dont care about the increase in frequency -> preferences to be given to read before the write
  - 
