## Is this actually a requirement?

A “People are sometimes unsure whether a camera is available.”:
Problem / observation

B “Technicians need to know what equipment is due back.”:
Stakeholder need / concern

C “The system shall record the expected return date for each booking.”:
Candidate requirement

D “The college should build a mobile app.”:
Solution idea

E “We assume all users will have a college login.”:
Assumption

F “A lecturer wants reliable availability information before promising equipment.”:
Stakeholder need / concern



## Requirements Surgery Overview
1. The system shall be user-friendly
   problem: "user-friendly" is an opinion and it can't be measured
   clarification question: what tasks are people finding hard to do right now?
   missing information: we need to know who the users are and how easily they should be able to complete2 the task

2. The system shall notify users about bookings.
   problem: it doesn't tell us how to notify the users
   clarification question: should we send a email or a text and when should it be sent?
   missing information: the rule for when the message sends and how =it gets delivered

3. The system shall allow staff to create, edit and delete bookings and send reminders
   problem: the sentence has lots of different actions in one rule
   clarification question: are all staff members allowed to do so or just mangers?
   missing information: we need to know what staff are allowed to do each of the actions

the system shall automatically send a confirmation email to the user after they make a booking 

## Develop functional requirements
1. FR-01: the system shall allow an approved user to see if requirement is available on a specific date
   source: a technician needs to know if an item is available before saying yes to a booking
   How could we verify it?: login and check if a camera is free.
2. FR-02: the system shall a technician change an item status to returned when someone brings it back
   source: technicians need to keep track of whats being returned
   how could we verify it? click return on an item in the system and check that it becomes free for someone else to book
3. FR-03: the system shall stop a user from booking something if someone already booked it the exact same time
   source: the problem where items can get booked twice by different people
   how could we verify it? Try book something that has already been booked and check that the system stops you with an error message.

## Quality requirements
NFR-01: security
quality requirement: the system shall make users have to login with their college email and password before they can book anything
why does it matter? to make sure only students and staff can take equipment and they don't get stolen or lost.
how could it be checked? open the booking website without logging in and check if it asks you for email and password.


## Applying to the project 
letting students book appointments online through a software system

Who provided the information or need?
Students and staff

What type of requirement is it? Is anything unclear?
it is a functional requirement but its too general. it doesn't say before how long from the appointment date this should be done or the exact services  to include

What question would you ask the stakeholder to clarify it?
How long in advanced should a student book and does it need approval?

How might you know whether the requirement has been satisfied?
use the system to book an appointment and see if it shows up for the staff

What information do you still need? Who could provide that information?
will the students need approval?, what happens if a student books and never shows up to the appointment?



















