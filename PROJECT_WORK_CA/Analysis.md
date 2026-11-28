## Analysis
#### Find: 
- FR3
#### Diagnose:
- what detail can customer/user update?
- is there a restraint on some changes?
- how would the information be of use when booking a facility?
#### Ask:
- facility managers
- organisation managers
- customers/users
#### Repair:
the system shall allow customers to update their name, email address, telephone number and address
#### Check:
on system change name, email address, telephone numebr and address then see if the system updated information

#### Find:
- FR4
#### Diagnose:
- what information should it display?
- what if the facility is unavailable?
#### Ask:
- organisation management
#### Repair:
the system shall display facility name, location, rules, availability and times displayed clearly
#### Check:
check for correct and clear labels ont he system

#### Find:
- FR5
#### Diagnose:
- should there be search filters available?
- should there be keywords thta would show siilar facilities?
#### Ask:
- customers/users
#### Repair:
the system shall allow customers to search for facilities by facility type, date, time and location
#### Check:
search with appropriate filter keys

#### Find:
- FR10
#### Diagnose:
- is there a specific deadline when you can't cancel a booking?
- can you postpone/reschedule a booking instead?
#### Ask:
- facility management
- organisation managemnet
#### Repair:
the system shall allow customers to cancel their confirmed bookings subject to the cancellation policy for the selected facility
#### Check:
cancel a booking

#### Find:
- FR11
#### Diagnose:
- when would reminders be sent?
- how should the reminders be sent?
- how often should reminders be sent?
#### Ask:
- customers
- organisation management
- staff
#### Repair:
the system shall send a booking reminder to the customer 24 hours before the scheduled booking
#### Check:
make a booking and check for reminders sent 24hrs before booked time

#### Find:
- FR7
#### Diagnose:
- who will approve the booking?
- will bookings be automatically approved?
- will some customers not be able to make bookings?
#### Ask:
- organisation management
#### Repair:
the system shall allow registered customers to select an available facility and time slot and submit a booking
#### Check:
create a desired booking according to the facility

#### Find:
- FR8
#### Diagnose:
- what happens when two bookings are made at the same time?
- how will customers know if a facility is reserved?
#### Ask:
- staff
- organisation management
#### Repair:
the system shall prevent a booking from being confirmed if the selected facility has an overlapping confirmed booking
#### Check:
create two overlapping bookings and check for error of one of bookings made

#### Find:
- FR14
#### Diagnose:
- should cancellations and no-shows be recorded seperately?
- how would the system know if there would be a no-show?
- who would be informed of this information?
#### Ask:
- staff
- facility management
- organisation management
#### Repair:
the system shall record cancellations separately from no-shows and store the date and time of each event
#### Check:
check does systems cancelations and no-shows are recorded seperately

#### Find:
- FR13
#### Diagnose:
- which staff authority controls what?
- does everyone in the staff control cancelations, bookings and managing facilities?
#### Ask:
- IT management
- organisation management
- staff
#### Repair:
the system shall allow authorised staff to create, amend and cancel bookings on behalf of customers according to their assigned permissions
#### Check:
create, amend and cancel a customer/user booking based on different staff authorities and see do all staff authorities match 

#### Find:
- FR16
#### Diagnose:
- when can a manager reject a booking?
- is there certain criteria that has to be met in order for a booking to be denied?
- how will customers know that booking was fairly reejected?
#### Ask:
- facility management
- staff
#### Repair:
the system shall allow facility managers to reject booking requests that do not meet the facility's booking rules
#### Check:
a facility manager rejects a customer/users booking

#### Find:
- NFR3
#### Diagnose:
- what is meant by simple?
- how easy should the system be to use?
- how would such booking process proceed?
#### Ask:
- organisation management
- staff
- custoemrs/users
#### Repair:
the system shall allow a customer to complete a facility booking in no more than five steps for ease of use
#### Check:
book a facility in no more then 5 steps

#### Find:
- NFR4
#### Diagnose:
- what is meant by consistent bookings?
- how will that be maintained?
- what is meant by accurate?
#### Ask:
- IT
- organisation management
- staff
#### Repair:
the system shall ensure that booking changes are shown available/unavailable and updated immediately after the booking is complete
#### Check:
book a facility with one customer, another customer checks if that facility is available
