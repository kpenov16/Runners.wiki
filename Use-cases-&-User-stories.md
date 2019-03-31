## UC: Create user
### US: As a guest of the website I would like to register as a user so that I can create my own runs and join others runs.(priority: high)  
Accept criteria:
- I can type user name and password in a registration form, after I confirm the registration if the user name is NOT already taken I would get a confirmation message. 
- I can type user name and password in a registration form, after I confirm the registration if the user name is already taken I would get a message telling me that the user name is taken and I need to choose another one. 
- At anytime before confirming the registration I can cancel it, this will not create a user even if a valid user name and password are typed in the registration form.
 
## UC: Login as a user
### US: As a registered user of the website I would like to loggin as a registered user so that I can create my own runs and join others runs.  
Accept criteria:
- When I as a registered user type my user name and password correctly and confirm the loggin form, I will log in and be able to see that I am logged in. 
- If I did not typed correct user name or password I will get a message telling me that, and will not be able to log in until I provide the correct user name and password.
- At anytime before confirming the login form I can cancel it, this will not log me in and my user name and password won't be saved.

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

(Kaloyan, priority: high or low ?) (Dictionary: A runner [Runner](https://github.com/kpenov16/Runners/wiki/Glossary) is a registered user. A guest is a non-registered user. )
## UC: Create run 
### US: As a runner I would like to be able to limit the number of participants so that we are not too many people running. 
Accept criteria: 
- During run creation I should be able to choose whether to define the maximum number of participants or not.
- If the maximum number of participants option is not chosen, there won't be a limit on the maximum number, and this should be default, in wich case I will be automatically added as a participant.   
- When I choose the maximum number of participants to be 1, there won't be other participants other than me.
- It won't be possible for me to create a run without me participating.   
- I won't be able to choose negative numbers or 0 as the number of participants. 
- When I choose any positive number, say 5, as the maximum number of participants, there is going to be set a limit of 5 participants in total for this particular run.
- If the maximum number of participants, say 5, is NOT reached, an unregistered runner can register for the run.
- If the maximum number of participants, say 5, is reached, an unregistered runner will NOT be able to register for that run.
- It won't be possible for an already registered runner to register for the same run again.
- An unregistered runner can register for more than one run at anytime if the limit is not reached even if the runs are at the same time.  
*** 
It won't be possible for me to create a run without me participating (What about if I want to be only an organizator and not participant will not that be possible? Yes if you register as an Organizer, you can organize a run and not participate in it. If you like you can join the run organized by you after you created it by registering as a runner).
*** 

(Kaloyan, priority: high or low ?) (Dictionary: A runner is a registered user. A guest is a non-registered user. )
## UC: Create run 
### US: As a runner I would like to be able to define the minimum number of participants so that the run will be executed only if the minimum number of participants are in place. 
Accept criteria: 
- During run creation I should be able to choose if I will define the minimum number of participants or not.
- If the minimum number of participants option is no chosen, there won't be limit on the minimum number, and this should be by default, in this case I will be automatically added as a participant. If I am not already added in other ways. There shouldn't be possible to be added more than once.    
- When I choose the minimum number of participants to be 1, there won't be other participants than me alone. If I shoose this option I should get a message teling me that I am the only participant. **(Could be a mistake here. Armandas)**
- If I choose the minimum number of participants to be higher than the prviously chosen maximum number of participants, then I should get a message teling me that I need to choose the minimum number of participants to be lower than the maximum number of participants. I shouldn't be able to create the run without having this criteria in place.     
- It won't be possible for me to create a run without me participating.   
- I won't be able to choose negative or 0 minimum number of participants. 
- When I choose any positive number, say 2, as the minimum number of participants, there is going to be set a limit of minimum 2 participants for this particular run to become active otherwize it will be on standby.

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




