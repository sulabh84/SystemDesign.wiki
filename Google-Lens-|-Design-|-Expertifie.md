### Requirements
#### Functional Requirements (Provided by interviewer)
* Text Translation, search, copy to clipboard.
* Solve mathematical equations
* Shop an item from its image
* Get food photos from menu
#### Non Functional Requirements (Not provided by interviewer)
* Availability
* Latency
* Privacy
#### Estimations
* 1 billion queries / day
* 2000 requests / sec
* 2-3 billion active users
#### Other Considerations
* Do i need to save images i process per user? - No
* Do i need to train my ML models? - extract feature from image to train ML Model
* if the AI Fails, how do i retrain my model? - if fails save the image for improving the ML algorithm
* So how much space do i need? - 4kb * 1billion = 4TB/day
* Daily sync this data to cold storage, so that it can be later used to retrain ML model offline? - ues
* Are the results personalized? - No
#### Deploying ML models
* Collect data - prepare good quality datasets
* Train Model - prepare model by training it with datasets and fine tune the algo
* Deploy - deploy the ML model such that it can interact with live traffic and give predictions
#### ML Model deployment on AWS
![image](https://user-images.githubusercontent.com/31788288/211478697-c27b456f-5ac1-40c7-a062-50d09efe06b5.png)
#### Design using pen and paper
![image](https://user-images.githubusercontent.com/31788288/211497707-78f097a1-14f8-482b-875c-0843eff0a4dc.png)
![image](https://user-images.githubusercontent.com/31788288/211499247-b7c1de3c-8cb6-4ad3-8659-3d822df6e436.png)





 