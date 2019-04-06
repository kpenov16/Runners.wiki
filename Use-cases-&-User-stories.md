# Table Of Contents
- [UC. Create user](#uc-create-user)
  * [US. priority HIGH. As a guest of the website I would like to register as a user so that I can create my own runs and join others runs](#us-priority-high-as-a-guest-of-the-website-i-would-like-to-register-as-a-user-so-that-i-can-create-my-own-runs-and-join-others-runs)
- [UC. Login as a user](#uc-login-as-a-user)
  * [US. priority HIGH. As a registered user of the website I would like to loggin so that I can create my own runs and join others runs](#us-priority-high-as-a-registered-user-of-the-website-i-would-like-to-loggin-so-that-i-can-create-my-own-runs-and-join-others-runs)
- [UC. Create a run](#uc-create-a-run)
  * [US. priority HIGH. As a registered user I would like to create a run](#us-priority-high-as-a-registered-user-i-would-like-to-create-a-run)
  * [US. User attempts to create a run without mandatory fields](#us-user-attempts-to-create-a-run-without-mandatory-fields)
  * [US. As a runner I would like to be able to limit the number of participants so that we are not too many people running.](#us-as-a-runner-i-would-like-to-be-able-to-limit-the-number-of-participants-so-that-we-are-not-too-many-people-running)
  * [US. As a runner I would like to be able to define the minimum number of participants so that the run will be executed only if the minimum number of participants are in place.](#us-as-a-runner-i-would-like-to-be-able-to-define-the-minimum-number-of-participants-so-that-the-run-will-be-executed-only-if-the-minimum-number-of-participants-are-in-place)
- [UC. Search run/runs](#uc-search-run-runs)
  * [US. Search runs by city](#us-search-runs-by-city)
  * [US. Search runs by the creator](#us-search-runs-by-the-creator)
  * [US. Search run by current location radius](#us-search-run-by-current-location-radius)
  * [US. Search run by user-defined address radius](#us-search-run-by-user-defined-address-radius)
  * [US. Limit number of searched runs](#us-limit-number-of-searched-runs)
- [UC. Sort runs](#uc-sort-runs)
- [UC. Cancel run](#uc-cancel-run)
  * [US. User cancel run one hour before run starts](#us-user-cancel-run-one-hour-before-run-starts)
  * [US. User cancel run 3 times in the row](#us-user-cancel-run-3-times-in-the-row)
  * [US. User does not meet up to his arranged run 2 times](#us-user-does-not-meet-up-to-his-arranged-run-2-times)
- [UC. Update run](#uc-update-run)
  * [US. Update run](#us-update-run)
  * [US. Achieve run on update](#us-achieve-run-on-update)
- [UC. Show mine previously created runs](#uc-show-mine-previously-created-runs)
  * [US. Archive on an expired run](#us-archive-on-an-expired-run)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>



## UC. Create user
### US. priority HIGH. As a guest of the website I would like to register as a user so that I can create my own runs and join others runs
Accept criteria:
- I can type user name and password in a registration form, after I confirm the registration if the user name is NOT already taken I would get a confirmation message. 
- I can type user name and password in a registration form, after I confirm the registration if the user name is already taken I would get a message telling me that the user name is taken and I need to choose another one. 
- At anytime before confirming the registration I can cancel it, this will not create a user even if a valid user name and password are typed in the registration form.
 
## UC. Login as a user
### US. priority HIGH. As a registered user of the website I would like to loggin so that I can create my own runs and join others runs
Accept criteria:
- When I as a registered user type my user name and password correctly and confirm the loggin form, I will log in and be able to see that I am logged in. 
- If I did not typed correct user name or password I will get a message telling me that, and will not be able to log in until I provide the correct user name and password.
- At anytime before confirming the login form I can cancel it, this will not log me in and my user name and password won't be saved.

## UC. Create a run
### US. priority HIGH. As a registered user I would like to create a run
Accept criteria:
- I will be able to enter a title text not more than 30 characters.(not mandatory) 
- If I choose no to enter a title the tile will be gaenerated automatically of my user name and city for exampe title: "Lady_runner, Copenhagen". 
- I **must** enter the longitude and latitude as a decimal pont numbers for the run starting point. (mandatory)  
- I **must** enter the run date within 7 days from the current date as a text in the format "dd/mm/yyyy", I should get an error message teling me what is wrong if I type incorrect information as described here.(mandatory) 
- I **must** enter start time from the current time today and anytime for the days after today, as a text in the format "hh:mm"(00:00-23:59), I should get an error message teling me what is wrong if I type incorrect information as described here.(mandatory) 
- I will be able enter the approximate distance that I am planning to run within 1 and 100 km as a number for example "12" km. I shouldn't be able to enter negative or 0 distance or bigger than 100 number. If I do not enter anything the distance won't be defined.(not mandatory)  
- I will be able to enter the approximate duration within 1 and 24*60 minutes as a number for example "75" min (1 hour and 15 min). I shouldn't be able to enter negative or 0 duration or bigger than 24*60 number. If I do not enter anything the duration won't be defined.(not mandatory)    
- I will be able to see my speed if I defined both distance and duration (Example: distance 10 km, duration 60 min, speed 6:00 min/km) otherwise I will be able to define it as a non-negative number for example: "mm:ss" min/km. (not mandatory)   
- I will be able to give a description to the run as a text with maximum number of 225 charectes. I shouldn't be able to enter more than the limit of 225 chrecters for the description. If I do not enter anything the description won't be defined.(not mandatory)     
- I will be prompted with information about missing mandatory fields if not all mandatory fields are filled-out and I won't be able to create the run untill they are filled-out correctly. 
- I will be able to cancel the run creation at any time which will not create the run and will bring me back to my main page.
- If all the mandatory fields and possibally optional fields are filled-out correctly I will be able to create a run by clicking on a create button after that the run will be created and searchable by others.        

### US. User attempts to create a run without mandatory fields
* User get a message which fields needs to be populated
* Run is not created

### US. As a runner I would like to be able to limit the number of participants so that we are not too many people running. 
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

### US. As a runner I would like to be able to define the minimum number of participants so that the run will be executed only if the minimum number of participants are in place. 
Accept criteria: 
- During run creation I should be able to choose if I will define the minimum number of participants or not.
- If the minimum number of participants option is no chosen, there won't be limit on the minimum number, and this should be by default, in this case I will be automatically added as a participant. If I am not already added in other ways. There shouldn't be possible to be added more than once.    
- If I choose the minimum number of participants to be higher than the prviously chosen maximum number of participants, then I should get a message teling me that I need to choose the minimum number of participants to be lower than the maximum number of participants. I shouldn't be able to create the run without having this criteria in place.     
- It won't be possible for me to create a run without me participating.   
- I won't be able to choose negative or 0 minimum number of participants. 
- When I choose any positive number, say 2, as the minimum number of participants, there is going to be set a limit of minimum 2 participants for this particular run to become active otherwize it will be on standby.

## UC. Search run/runs

### US. Search runs by city
User inserts:
* City name

### US. Search runs by the creator
User insert:
* Creator a username

### US. Search run by current location radius 
User enters:
* Maximum radius around the current location  

### US. Search run by user-defined address radius 
User inserts:
* The address 
* Maximum radius

### US. Limit number of searched runs
User chooses:
* Limit values between 10, 50, 100 and no limit

## UC. Sort runs
* number of participants
* closest runs
* creator rating

## UC. Cancel run
* User cancel the run
* User notifies participants

### US. User cancel run one hour before run starts
Accept criteria
* Each participant of the run receives an email with information about a canceled run
* Information - run title, creator, location, time and when it was canceled  

### US. User cancel run 3 times in the row
Accept criteria:
* User misses rights to create a run event. 

### US. User does not meet up to his arranged run 2 times
Accept criteria:
* User misses rights to create a run event. 

## UC. Update run
User updates one or more of run fields

### US. Update run
Accept criteria:
* All run field is updated with new values

### US. Achieve run on update
Accept criteria:
* Run achieved on each update


## UC. Show mine previously created runs
### US. Archive on an expired run 
* Accept criteria: expired runs are archived

## UC. Track run
### US. As a user, I would like to know my split time when I pass the waypoint on the route.
**Accept criteria:** 
- Before I start the run, I will be able to see all the waypoints I have to complete
- When I start the run, I will be able to see waypoints on the route I competed at any time.
- When I pass a waypoint on the route, I will be to see split time between the last waypoint and the current waypoint.



