#### Functional Requirement
* Rider
  - Request for a ride -> provide destination
  - see near most driver
  - ETA of the driver, ETA to their destination
  - Ratings
  - Payments -> Out of scope
  - History
* Driver
  - Driver should be notified about the ride, should be able to accept or reject and confirmation
  - Location of the customer and share their live location
  - start and end the ride 
  - Ratings

#### Non Functional requirement
* High availability
* Low latency
  - Real time location of the driver and the rider
  - ETAs should be real time
* Consistency -> its okay if drivers location on the app is not consistent with their current location. Delay of few secs is fine
* Consistency required for booking the ride 

#### Estimations
* QPS
* Capacity

#### High Level Design
* APIs
  - Registration Apis -> Driver, Rider (HTTP)
  - Login Apis -> Driver, Rider (HTTP)
  - Request Ride -> Rider (HTTP with BOSH)
  - Accept Ride -> Driver
  - Web sockets are always established with the driver so that requests for the rides can be sent to the driver, alternative is to do long polling for the driver
  - Web socket connection established for rider as well as driver once the ride is accepted (Rider with server, Driver with server)
    - Share live location of both rider and driver 
    - Show the ETAs to the driver/rider
      - When driver is arriving 
      - During the ride
    - Start ride, End Ride
  - AddRatings -> Driver, Rider (HTTP)
  - GetRideHistory -> Driver, Rider (HTTP)

#### Database Design
* Rider
  - RiderId
  - RiderName
  - Contact Details
  - CreationTimeStamp
  - OverAllRating
* Driver
  - DriverId
  - DriverName
  - Contact Details
  - CreationTimestamp
  - Car details
  - OverAllRating
* Ride
  - RideId
  - DriverId
  - RiderId
  - RideTime
  - PaymentDetails
  - RideDuration
  - CreationTimestamp
  - Source
  - Destination
  - RideStatus
  - Rating from Rider to Driver
  - Rating from Driver to Rider


![image](https://user-images.githubusercontent.com/31788288/219766930-585891a9-8e27-4c07-9545-e6bc0e8da686.png)
![image](https://user-images.githubusercontent.com/31788288/219767054-22aa14b6-0991-433a-8d08-4af5a0913ddb.png)
![image](https://user-images.githubusercontent.com/31788288/219771737-48e66593-3ba6-4492-bd93-98cdf7ac78b2.png)
![image](https://user-images.githubusercontent.com/31788288/219771226-cefddf3e-2454-4840-8a88-d7ba49827589.png)

#### Questions
* What is surge price?
![image](https://user-images.githubusercontent.com/31788288/219776854-4b98523a-082b-4655-ad03-a78ace52dd90.png)
