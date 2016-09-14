jaclarke [9:51 AM]  
FROM TAIGA WIKI:
enter the group with your username
authenticate with phone number
people just know you by your username
**press the image and the name comes up, covering the messages which is key
**icons identify the people, more playful than color coding

jaclarke [12:43 PM]  
ISSUE: MULTI-PERSON CONVO WHERE USERS DO NOT HAVE ALL RECIPIENTS IN THEIR CONTACTS
1. (Jared) Check if all user_ids in convo are in contacts Cache, if that make API call to users_all, gather the usernames and SQL code will add them as unknown users (known=0)
2. (John) When creating a convo perform the following operation:
for user0 in recipients: (n)
   contacts = user0.contacts
   for user1 in recipients: (n)
       if user1 not in contacts: (m)
           add user1 as an unknown user for user0
The issue is balancing numerous O(n) API calls with 1 O(n^2*m) ~ O(n^3) API call.

jaredhanson11 [5:09 PM]  
TODO:
Client:
1) change create convo to send `recipients` as a comma separated list of user_id’s instead of usernames 
2) send read receipt
3) accomodate contacts to handle known members
4) hit main_page instead of contacts, convos on launch
Server:
1) delete message through read receipt
2) main page, including adding known associates
3) changing contacts table to handle known associates


----- July 16th -----
jaredhanson11 [7:54 AM]  
Client side: On start conversation, have a quit button if you don’t want to start a conversation and accidentally click it.