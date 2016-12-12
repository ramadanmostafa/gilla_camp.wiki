Welcome to the gilla_camp wiki!

Create a software for “Gila Breath Camp,” a summer camp for kids.  The software must support the work of the camp’s registration clerk which is to handle applications to camp, payments, mailing of notices of acceptance and arrival instruction packets, check-in of campers, and assignment of campers to bunkhouses and teams. Do not make the software for network use, just offline use on a one desktop.
 The user interface for the software does not need to be fancy. It can be very simple with few clickable buttons or it can just be text-intensive.
Gila Breath Camp offers three camps every summer. Each camp lasts for two weeks (weeks 2-3 in June, weeks 2-3 in July, and weeks 2-3 in August).  Campers apply to attend any one of these in a given year.   
Applications and payments ($1000 check) must be received two months prior to the start of camp, but no earlier than eight months before the start of camp.  Campers age must be between 9 and 18. You must add a button to open a text file that says: “Congratulations! You have been accepted for the camp starting in (Start Date)”.  (The date of this mailing is used in determining possible refunds—see below.)  Each camp has a limit of 36 girls and 36 boys.  Applications are accepted until this limit has been reached. 
Upon arrival of the camper, the registration clerk checks him/her in and verifies that the required items are with the camper. Create a check list having the following items (helmet, medical forms, safety shoes, sunscreen lotion). If any item is missing check the item from the list and print out the checked item to a text file named (Missing Items).
Following check-in, the registration clerk assigns each camper to a bunkhouse and a team. There are three bunkhouses for girls and three for boys.  Each bunkhouse can accommodate twelve people.   
If a request for cancellation and refund is received, the registration clerk must process it. Cancellation of enrollment and refund of payment is allowed as follows: 90% if less than or equal 3 weeks of mailing of notice of acceptance and arrival instructions; 45% if less than or equal 6 weeks of mailing; 0% after this. 
 The assignment process should assign every girl to a girls’ bunkhouse and every boy to a boys’ bunkhouse.  Other than this, the assignment process should attempt to balance ages and number of campers within each bunkhouse.  Each girls’ bunkhouse should have about the same number of girls in it and should have about the same distribution of ages of girls in it. (Distribute the 18-year olds evenly across bunkhouse, the 17-year olds, the 16-year-olds, and so on.)  The same kind of thing is true for boys’ bunkhouses. 
Assignment of campers to teams should follow similar rules regarding ages, and number of campers.  (Teams are groups of campers who work together on various projects and contests during the camp.)  Members of teams don’t have to be in the same bunkhouses. There are 4 teams, each team has 18 campers. If possible, try to keep the ratio of boys the same as girls in each team.

It should look something like this. And if all fields are checked the student will be checked in
Also in the Database add a Boolean field to the camper table. Field name is: (Checked in?)
and the values are Yes/No
if all the items are checked in and the button (Check Camper In) is clicked then the value of the Boolean changes to YES
if any item is missing just open a text file saying: Please bring in (and print the items without check marks in the text file)

 Notes:
Add, update and delete a camp should also add, update and delete a bunckHouses and teams 
check-in forum should assign student to a camp, bunckhouse and a team if he paid the fees 
each camp record in the database has to have a cost column 
To-do
•	When adding, updating or deleting a camp, do the same for the bunck houses and teams related to them, get the number from the textbox
•	Draw the check-in forum which should assign a student to the camp , the right bunkhouse and team if he already paid for the camp

