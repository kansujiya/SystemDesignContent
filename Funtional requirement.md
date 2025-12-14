Funtional requirement 

User onbaording
Merchent Services onbarding
Service rating / review
Search service 
Serive Details



NFR
- Avibality 
- Eventual consistancy 
- Resilent 


BOE
- Ready haevy system 

No of users - 1B - 200M Active user
200M * 6 = 1200 M
1200M/24*60*60 = 13K TPS

Storage Planning - 10k service Daily 
- 10k * 10MB * 5 * 2 MB = 2 TB 

HLD 

FrontEnd -> CDN -> Gateway -> [User Service / Search Service / Service Onbaording / NoSql / merchent service / offer service]

/UserLogin
/UserSignUp
/categries
/Search
/serviceDetails

SequenceDaigram for Service Details
--------------------------------------------------------------------------------------------
Uber 

Funcational Requirment 
 
User Login & Singup 
Search Destination & Show cabs
Book a cab for detaination using PIN
Notification Driver accept/Reject ride
Real time tracking 
show Source to Destination time
ride sharing 

NFR
- Availability 
- latency 
- Ressilency 
- performent 
- Security
- Scalable 

BOE 

Total - 1B Active user - 200M
200M * 2 = 400M = 200 TPS
Total Cabs - 10M
10M * 10 = 100M = 100TPS
200 + 100 = 300 TPS
Rider & Driver ride info's storage - 100 byte * 200M  = 1T Daily * 30 = 30 TB 

Quad Tree database - Search cab 
Users - Sql 
Ride info - Sql 

Service 
- UserService 
- Search Service 
- Booking Service 
- Cab service
- Tracking Service 
- Notification Service 
- Analytics Service
- Payment Service 

Usecase 
- Book a ride 
- Calculate destiantion time 

Search destination -> Book Ride -> Cab assignment -> Real time track

user Current location -> Tracking service calculate reach time (based on distance, speed)
