### General:  

In part 3, the major data classes should be designed and implemented. A UML diagram will also be created. UI classes should be deferred until part 4. The basic structure of the application should be done.   

Part 4 should be focused on the UI and basic application functionality. Single user use cases are covered for this part.   

Part 5 should be focused on networking, integration,and debugging. Most (if not all) of the networking parts should be deferred until this part. Use cases that require networking and multiple users are covered here. As well as the additional requirements.  


### Planned for Part 4:  

01.01.01: As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.  
01.02.01: As an owner, I want to view a list of all my things, and their descriptions and statuses.  
01.03.01: As an owner, I want to view one of my things, its description and status.  
01.04.01: As an owner, I want to edit a thing in my things.  
01.05.01: As an owner, I want to delete a thing in my things.  

02.01.01: As an owner or borrower, I want a thing to have a status of one of: available, bidded, or borrowed.

03.01.01: As a user, I want a profile with a unique username and my contact information.  
03.02.01: As a user, I want to edit the contact information in my profile.  
03.03.01: As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.    


### Planned for Part 5:  

04.01.01: As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all the keywords.  
04.02.01: As a borrower, I want search results to show each thing not currently borrowed with its description, owner username, and status.  

05.01.01: As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).  
05.02.01: As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.  
05.03.01: As an owner, I want to be notified of a bid.  
05.04.01: As an owner, I want to view a list of my things with bids.  
05.05.01: As an owner, I want to view the bids on one of my things.  
05.06.01: As an owner, I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined.)  
05.07.01: As an owner, I want to decline a bid on one of my things.  

06.01.01: As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.  
06.02.01: As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.  

07.01.01: As an owner, I want to set a borrowed thing to be available when it is returned.  
08.01.01: As an owner, I want to define new things while offline, and push the additions once I get connectivity.  


### Additional requirements:   
(to be accomplished in project 5)
 
**Photographs**  
09.01.01: As an owner, I want to optionally attach a photograph to a thing of mine.  
09.02.01: As an owner, I want to delete any attached photograph for a thing of mine.  
09.03.01: As an owner or borrower, I want to view any attached photograph for a thing.  
09.04.01: As a system admin, I want each photograph to be under 65536 bytes in size.  

**Location**  
10.01.01: As an owner, I want to specify a geo-location on a map of where to receive a thing when I accept a bid on the thing.  
10.02.01: As a borrower, I want to view the geo-location of where to receive a thing I will be borrowing.  

**"Wow"**  
Non-trivial requirement(s) on approval from the TA. Got Approved on 'US 11.01.01: Rate Owner'

### Planned for Part 6:  
Implement the use cases for:  
- US 05.03.01, As an owner, I want to be notified of a bid.  
- US 08.01.01, As an owner, I want to define new things while offline, and push the additions once I get connectivity.  

Implement the test cases for:
- 09.01.01: As an owner, I want to optionally attach a photograph to a thing of mine.  
- 09.02.01: As an owner, I want to delete any attached photograph for a thing of mine.  
- 09.03.01: As an owner or borrower, I want to view any attached photograph for a thing.  
- 09.04.01: As a system admin, I want each photograph to be under 65536 bytes in size. 
- 10.01.01: As an owner, I want to specify a geo-location on a map of where to receive a thing when I accept a bid on the thing.  
- 10.02.01: As a borrower, I want to view the geo-location of where to receive a thing I will be borrowing.  
- 11.01.01: As a borrower, I want to rate the owner.  

Fixing bugs and finding faults in the source code such as:    
- ListViews don't always update when a new item is added to the list   
- Fix android emulator, right now it sometimes freezes when leaving the app   
- Refactor the newer classes   
- Redesign the layout and flow of the app  
- Implement true notifications(the sound and vibration kind)  

 


