# Voter Registration

You are tasked with designing a voter registration system for a small democratic nation. Every citizen of this country has a valid ID card with a corresponding number. The country maintains a ledger of the ID numbers of all citizens. The process of registering to vote is as follows:

- A citizen who is not registered to vote can fill out and submit a registration application with certain pertinent information (e.g. name, address, age, ID number, etc.)
- On application the citizen can choose to register with one of the parties, party #1 or party #2, or to not register with a party. 
- The application is then processed, in order to ascertain that the citizen meets all the requirements necessary in order to vote (e.g. they are old enough, have lived in the country for long enough, aren't a felon, etc.). While the application is being processed, the citizen cannot vote, and they cannot submit another application. 
- Once an application has been processed, the citizen either accepted or rejected. If they are accepted, they are able to vote in national elections. If they chose to register with a political party, they are also able to vote in elections specific to that party. A citizen who has been accepted is not able to submit a new registration application. 
- If a citizen was rejected, they are not able to vote in any elections, and they are only able to submit a new registration application if they submit it with an appeal.

## Part 1a

Describe using words and drawings how you would design a program that allows citizens to submit an application and takes appropriate action based on the current status of that citizen. 

## Part 1b

Design, using pseudocode, a system to handle voter registration. You can make the following assumptions:
- There is a ledger of the names and ID numbers of all citizens, which you (the developer of the program) have access to. 
- On the registration form, a citizen fills in their name, date of birth, and ID number.
- The only criteria for being eligible to vote are that the citizen is over 18 and has a valid name and ID number. 

Do not worry about writing code that resembles any particular language--we want to see the kind of code you would want to be able to write. The goal here is to see how people naturally go about solving problems like this.

## Part 2 

One possible approach to solving this problem is using states. Here is an example of what a state diagram for this program may look: 

