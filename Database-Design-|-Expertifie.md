* Identify Entities
* Identify Relationships
* Remove Redundant Relationships
* For Many to Many Relationships, create an association entity
* Normalization of data
  - it is a process of organizing the data in database
  - it is used to reduce redundancy. It is also used to eliminate the undesirable characteristics like Insertion, Update and Deletion anomalies
  - it divides the larger table into the smaller table and links them using relationships
  - The normal form is used to reduce redundancy from the database table

#### Normal Forms
* 1st NF - if a relation contains a composite or multi-valued attribute, it violates first normal form. A relation is in first normal form if every attribute in that relation is single valued attribute. E.g. One person has multiple phone numbers
* 2nd NF - relation must be in first normal form and relation must not contain any partial relationship. A relation is in 2NF if it has No Partial Dependency. Non Prime attribute should be dependent on Prime attribute. E.g. person to location to Pin code (location to pincode 1-1 relationship)
* 3rd NF - it should be 2NF and there is no transitive dependency for non-prime attributes. E.g. person to state to country (state to country 1-M relationship)

#### Indexes
* Storing data by sorting in a particular format to make your read query efficient. write will be slower with indexes
* Clustered - sorting is performed on the table. By default there can be only one clustered index
* Non-Clustered indexes - index is sorted but data might not be present in the sorted order. indexes are sorted separately


