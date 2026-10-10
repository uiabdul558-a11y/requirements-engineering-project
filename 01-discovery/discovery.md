# Week 1 — Initial Discovery
## 1. Facts
1. A college wants a shared system for students and staff
2. this system will allow to book shared equipment
3. At the moment they are managed with emails, spread sheets and informal arrangements
4. equipment is being double booked
5. equipment is not being returned when expected
6. people are unsure if the equipment is available
7. students don't know who to contact to borrow equipment 
## 2. Assumptions
1. students and staff are the main users of the system
2. there will be a need to log in to the system
3. there will be a need to provide a return date and time when booking equipment
4. staff will need to approve requests and manage bookings
## 3. Unknowns
1. who will be managing bookings
2. what happens if equipment is returned late
3. what's the max limit of items that can be booked at once
4. how long can someone keep the equipment
## 4. Stakeholders
1. students - know when the equipment is available and book easily
2. staff - spend less time checking everything manually
3. teachers - to know if needed eqipment is available for a class
4. maintenance staff - knowing if any equipment is missing or damaged
5. security staff - make sure nothing is lost or stolen or taken without approval
## 5. Goals
1. Stop double booking
2. help show availability and make stuff clearer to staff and students
3. reduce time spent managing bookings manually
## 6. Scope
1. in scope: managing bookings such as cameras, laptops and special equipment and checking availability and user authentication 
2. out of scope: buying new equipment, payment for being late (late fee) or for any damages
## 7. Candidate Requirements
Functional:
1. the system shall allow users to request equipment at specified time and date
2. the system shall not let users to book equipment that's already booked for a selected time
3. the system should give the user correct information and details for their specific equipment being booked
4. the system shall allow the staff to view the schedule of when the equipment is expected to be returned

   
Non functional:
1. security: the system shall only allow the users who are authenticated by the college
2. reliability: the system shall update availability status to insure that there's no equipment being booked twice at the same time
## 8. Requirement Surgery
R1: The system should be easy to use:
1. its weak because the word easy can't be tested and every user could find it different so its undefined
2. the system shall allow a person who is using it for the first time to complete the booking in under 2 minutes.

R2: The system should be secure: 
1. weak because the word secure doesn't show a specific threat or concern. 
2. 2. the system shall require all users to authenticate using the college email and password before viewing and booking equipment. 
