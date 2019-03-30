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

(Kaloyan, priority: high or low ?) (Dictionary: A runner is a registered user. A guest is a non-registered user. )
## UC: Create run with maximum number of participants
### As a runner I would like to be able to limit the number of participants so that we are not too many people running. 
Accept criteria: 
- During run creation I should be able to choose if I will define the maximum number of participants or not.
- If the maximum number of participants option is no chosen, there won't be limit on the maximum number, and this should be by default.   
- When I choose the maximum number of participants to be 1, there won't be other participants than me alone.
- It won't be possible for me to create a run without me participating.   
- I won't be able to choose negative number or 0 number of participants. 
- When I choose any positive number, say 5, as the maximum number of participants, there is going to be set a limit of 5 participants in total for this particular run.
- If the maximum number of participants, say 5, is NOT reached, an unregistered runner can register for the run.
- If the maximum number of participants, say 5, is reached, an unregistered runner will NOT be able to register for that run.
- It won't be possible for an already registered runner to register for the same run again.
- An unregistered runner can register for more than one run at anytime if the limit is not reached even if the runs are at the same time.  
*** 
It won't be possible for me to create a run without me participating (What about if I want to be only an organizator and not participant will not that be possible? Yes if you register as an Organizator, you can organize a run and not participating in it. If you like you can join the run organized by you after you created it by registering as a runner).
*** 

## UC: Create run with minimum participants 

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




