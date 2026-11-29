## 1. Process Modelling
- the process being modelled is the facility booking process. It shows how a customer searches for a facility, checks availability, makes a booking and receives confirmation. It also shows how the system, staff and facility management are involved in handling bookings
## 2. Purpose
- to show the sequence of activities involved in booking a facility and how different stakeholders interact throughout the process
## 3. Activities
#### customer/users
- search for facilities/availability
- select facility and time
- confirm booking
- choose different time/facility
- recieve confirmation
- view bookings
- cancel booking
- exit
#### system
- display available facilities/times
- check availability and booking rules
- confirm booking
- send confirmation/reminder
- update booking records
#### facility management
- review booking requests
- confirm booking/update details
#### staff
- reject booking and notify customer/users
- manage bookings, cancellations, no-shows
- record details in system
## 4. Decision and Guards
- is the facility available?:
yes -> system continues
no -> customer/users select a different facility/time/date
- is the booking approved?:
yes -> booking confirmed
no -> booking rejected, customer/user notifyed
- does customer want to cancel?:
yes -> cancellation processed and recorded
no -> booking remains active 
## 5. Unknowns
- Do all bookings require approval from a facility manager?
- Can customers book facilities without an account?
- Can customers change an existing booking?
- How far in advance can customers make bookings?
- Are there cancellation deadlines?
- What happens if a customer does not attend a booking?
- Can staff override an existing booking?
- What happens if a facility becomes unavailable after a booking is confirmed?
## 6. Modelling Decision
- a swimlane activity diagram was chosen because the booking process involves different stakeholders who have separate responsibilities
- the swimlanes separate activities of the customer, system, facility management and staff which makes it easier to understand who is responsible for each activity and how information moves between them
- decision points were included to show what happens when a facility is unavailable or a booking is rejected
## 7. Reflection
- the swimlane activity helped me understand the booking process in more detail and identify how the different stakeholders interact with the system
- it also helped highlight important decisions, such as checking facility availability and deciding whether a booking should be approved or rejected
- some parts of the process still require clarification, particularly booking approvals, cancellation policies and staff permissions. These questions will need to be investigated further to ensure the proposed system reflects the actual needs of the organisation
