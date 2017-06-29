# Escrow

Consider a program that handles escrow agreements between two parties--say, for instance, a buyer and a seller of a house. The agreement should work like this:

- The buyer and seller work out the terms of the agreement--that is, how much the buyer will pay for the house and under what conditions the sale will go through. 
- The buyer puts the money in an escrow account. Once it is there, neither the buyer nor the seller can access that money. The buyer can only put money in the escrow account once.
- If the conditions of the agreement are met, the money in the escrow contract is released to the seller. If the conditions of the contract are not met (by a certain amount of time?) the money in the escrow contract is released back to the buyer. 

## Part 1

Describe using words and/or pictures how you would design a program to handle this system, including what tools/abilities you would need to do so. 

## Part 2

Design, using pseudocode, a system to handle escrow agreements. You can make the following assumptions:

- The buyer and seller have already agreed upon the amount of money being paid and the terms of the agreement 
- Both the buyer and seller have some sort of account that holds money
- The only term of the agreement is that the house must pass an inspection, and you have a function called inspectHouse that returns true if a given house passes the inspection, and false otherwise.

# Voter Registration

You are tasked with designing a voter registration system for a small democratic nation. Every citizen of this country has a valid ID card with a corresponding number. The country maintains a ledger of the ID numbers of all citizens. The process of registering to vote is as follows:

- A citizen who is not registered to vote can fill out and submit a registration application with certain pertinent information (e.g. name, address, age, ID number, etc.)
- On application the citizen can choose to register with one of the parties, party #1 or party #2, or to not register with a party. 
- The application is then processed, in order to ascertain that the citizen meets all the requirements necessary in order to vote (e.g. they are old enough, have lived in the country for long enough, aren't a felon, etc.). While the application is being processed, the citizen cannot vote, and they cannot submit another application. 
- Once an application has been processed, the citizen either accepted or rejected. If they are accepted, they are able to vote in national elections. If they chose to register with a political party, they are also able to vote in elections specific to that party. A citizen who has been accepted is not able to submit a new registration application. 
- If a citizen was rejected, they are not able to vote in any elections, and they are only able to submit a new registration application if they submit it with an affidavit.

## Part 1

Describe how you would design a program that allows citizens to submit an application and takes appropriate action based on the current status of that citizen. State if there are any tools/abilities that would be useful or necessary to have in a language in order to accomplish this. 

## Part 2

This nation has a major nationwide election once per year. In the interest of fairness and security, it is important that each eligible citizen is able to vote once and exactly once. Explain how you would devise a program to handle the voting process that ensures that citizens who have not yet voted are able to, and citizens who have already voted are not able to. 

# Treasury/Money

Suppose we have a program with Treasuries and a Money. A Treasury has a Money field, and functions to withdraw Money and deposit Money. We want this Money object to reflect out intuitive assumptions about how we use and exchange actual money. For instance, each Treasury should have its own currency--that is, given treasury1 and treasury2, you should not be able to withdraw money from treasury1 and deposit it into treasury2. Furthermore, you should be able to use money in programs to obtain other objects--that is, you should be able to make transactions with Money--and a program should be able to specify that it only accepts the Money of a particular treasury, or that it accepts Money objects from any Treasury. 

- How could we ensure that each Treasury has its own Money?
- Where and how should money be created?
- What should happen to a Money object after it is used in a transaction?
- Are there any specific tools/abilities in a language could would make it easier to handle this situation? 
- How would you describe the relationship between Treasury and Money? Be as specific as possible. 

# Lottery Ticket

Suppose that this program also has a Lottery object and a LotteryTicket object. A Lottery object has functions to buy a LotteryTicket in exchange for Money, to check whether a LotteryTicket won, and to redeem a winning LotteryTicket for Money. Following our intuitive notions of how a lottery ticket should work, you should only be able to redeem a winning LotteryTicket if it belongs to you (that is, you are the one who bought it), but anyone can check that a LotteryTicket won, regardless of whether they own the LotteryTicket.

- How can we implement this notion of ownership in this program?
- What should the parameters be of the checkTicket function and the redeemTicket function?
- Are there any specific tools/abilities in a language could would make it easier to handle this situation? 
- What should happen to a LotteryTicket after it is redeemed?
- How would you describe the relationship between Lottery and LotteryTicket? Be as specific as possible.

# Reading Exercise

Consider the following Obsidian code:
```
main contract Test1 {
   int x;

    Test1() {
        this.x = 1;
    }

    transaction u(int y) {
    ->S1({z = y});
    v();

    }
    
    transaction v(){
        x = 17;
    }

    State S1 {
        int z;
        
        transaction v() {
            x = z;
        }
        
        transaction w() {
            x = 25;
        }

    }
}
```
Suppose you have an instance of the Test1 contract called tst1. 
What do think the result be of calling tst1.u(9)? 
What will the result be of calling tst1.w() after that?

# RSA Encryption

The RSA encryption is a widely-used system of public key cryptography that involves generating a public and private key. Put simply, the idea behind RSA is that is very easy to multiply 2 primes together, but very hard, when given a number that is the product of 2 primes, to figure out what those primes are. The algorithm for key generation is as follows:

1) Select two prime numbers, p and q. 
2) Compute n = pq and phi = (p-1)(q-1)
3) Compute e, the public exponent, based on phi. 
4) Compute d, the private exponent, based on e and phi. 
5) The public key is (n,e) and the private key is (d,p,q). 

You will implement a transaction called createKey that takes 2 ints, p and q (assumed to be positive and prime) and a bool, private. The transaction will generate both a public key and a private key. If private is true, you will enter a state where both the public and private keys are accessible; if private is false, you will enter a state where only the public key is accessible. For the purposes of this exercise, it is not necessary to know how e and d are computed--these processes will be provided with transactions called computeE and computeD, contained in separate states. 

# Obsidian Tutorial

Obsidian is a blockchain-based language that allows users to write programs comprised of contracts and transactions. A program may contain any number of contracts-- exactly one of these must be a "main" contract. Each contract may contain fields of primitive type or contract type; constructors; transactions; and states. A transaction takes any number of parameters and optionally return a value. If you are familiar with Java, you may think of contracts as being similar to classes and transactions as similar to methods. This is an example of what a simple contract may look like:
```
main contract IntContainer {
   int x;
   string s;
   bool b;

   IntContainer() {
       x = 1;
       s = "hi";
       b = true;
   }
   
   transaction setX(int newX) returns int {
      int oldX = x;
      x = newX;
      return oldX;
   }
}
```
Once a contract has been written, the client writes a separate program wherein they can make a new instance of a contract and execute its transactions.
```
main contract IntContainerClient {
   transaction main(remote IntContainer container) {
      int oldX = container.setX(42);
      container.setX(2);
   }
}
```
A state is a block of code with the distinction that the client can only access whatever is in that block if they are in the corresponding state. You enter a state using a state transition. Take this contract, for instance:

```
main contract StateTest {
    int x;
    string s;
    bool b;

    StateTest() {
        x = 2;
        s = "abc";
        b = true;
    }

    transaction setX(int newX) returns int {
        int oldX = x;
        x = newX;
        -> S1;
        return oldX;
    }
    state S1{
        transaction setS(int newS) returns string {
           string oldS = s;
           s = newS
           return oldS;
        }
    }
}
```

Note that you can only execute the setS transaction if you are in state S1, and the only way to enter S1 is to execute the setX transaction, as it contains the state transition "->S1;". If you attempt to execute setS when you are not in S1, you will get an error. 
States can also have their own fields, and you can initialize the fields of a state using a state transition, e.g.: 
```
transaction toS1(string newS) {
        ->S1({s1Str = news});
    }
    state S1{
        string s1Str;
        transaction setS() returns string {
           string oldS = s;
           s = s1Str;
           return oldS;
        }
```