## UC1: Create a basic run
User inserts: 
* run title
* run location
* run date
* run distance
* run duration
* run description

### US1.1: User attempts to create a run without mandatory fields
* User get a message which fields needs to be populated
* Run is not created

## UC2: Create an extended run
User inserts:
* maximum number of participants
* minimum number of participants

## UC3: Search runs by city
User inserts:
* City name

## UC4: Search runs by the creator
User insert:
* Creator a username

## UC5: Search run by current location radius 
User enters:
* Maximum radius around the current location  

## UC6: Search run by user-defined address radius 
User inserts:
* The address 
* Maximum radius

## UC6: Limit number of searched runs
User chooses:
* Limit values between 10, 50, 100 and no limit

## UC7: Sort runs by
* number of participants
* closest runs
* creator rating

## UC8: Cancel run
* User cancel the run
* User notifies participants

### US8.1: User cancel run one hour before run starts
Accept criteria
* Each participant of the run receives an email with information about a canceled run
* Information - run title, creator, location, time and when it was canceled  

### US8.2: User cancel run 3 times in the row
Accept criteria:
* User misses rights to create a run event. 

### US8.3: User does not meet up to his arranged run 2 times
Accept criteria:
* User misses rights to create a run event. 

## UC9: Update run
User updates one or more of run fields

### US9.1: Update run
Accept criteria:
* All run field is updated with new values

### US9.2: Achieve run on update
Accept criteria:
* Run achieved on each update


## UC:10 Show mine previously created runs
### US10.1: Archive on an expired run 
* Accept criteria: expired runs are archived




