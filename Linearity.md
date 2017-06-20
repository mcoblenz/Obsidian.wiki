We plan to support some form of linearity in Obsidian so that we can provide static guarantees regarding creation and destruction of resources.

## Restrictions ##
### Creation ### 
Creation of resources may need to be restricted. For example, a Treasury contract can print money, but only the Treasury has this ability. Though others may hold money, money cannot be created or duplicated outside the Treasury contract. Even within the Treasury, we may want to guard against accidental creation or duplication of money.

### Destruction ###
In traditional OOP languages, references to important resources can be dropped, causing those resources to be garbage-collected. We will guard against this in Obsidian by preventing resource-type objects from being destroyed accidentally. However, they can be disposed of permanently by sending them to the Trash. In the above Treasury example, anyone can intentionally throw money away, but presumably only the Treasury will do this intentionally. All contracts will be protected from accidental loss of resources.

## Issues ##
- What user-visible name should we use for linearity?
- Who can create a linear resource?
- Who can destroy a linear resource?
- What happens to an owning reference after ownership is given away? What can be done with the residual?
- Under what circumstances can a resource be mutated?
- Under what circumstances is typestate available?

### User-visible name options ###
1. `resource` emphasizes the notion that these should not be created or destroyed improperly.
2. `owned` makes the ownership aspect clear and offers an opportunity to specify the ownership relation.
The relationship with ownership types is potentially a cause for confusion among readers of our papers, but we can clarify this in the text. Ownership types are not in sufficiently broad use that this is likely to confuse any real users.

We should reserve `managed` for a separate (future) feature, in which some kind of registry tracks who owns each instance of a given resource.

### Restrictions on types ###
For a given resource object, there may be two kinds of references:
1. Owning references
2. Unowning references (that is, references to an object to which there is some other owning reference).
What names do we give these? The latter will exist as a result of ownership transfer of an owned reference, but may also occur in other cases.

### Restrictions on transaction arguments ###
1. By default, passing linear resources is an ownership transfer.
2. An argument might specify that it takes an unowned reference. Owned references are presumably subtypes of unowned references and could be passed to an argument that did not require ownership. Should these be supported? If so, what should they be called?
3. An argument might require an owned reference but then transfer ownership back after returning (`borrowed`).

### Restrictions on transaction return types ###
1. The returned reference might be an owning reference (default).
2. The returned reference might be a non-owning reference. Do we actually support that? If so, what is the keyword designating it?

### Creation of linear resources ###
Options include:
1. Contract ownership: an object is declared to be "owned" by instances of a particular type. Only code statically in the owning contract may instantiate the owned contract.
2. Path dependent ownership: extends type ownership with [[path dependent types|Path-Dependent-Types]]. When an object instantiates a resource, the resource is not interchangeable with other resources created by other instances of the owning contract.
3. Off-chain only: resources must be created off the blockchain (i.e. in a client). This approach is likely too restrictive. For example, consider a virtual currency that needs to control inflation, etc. by printing virtual currency at a programmatically-determined rate.

### Destruction of linear resources ###
Options include:
0. Strictest possible: use a static analysis to try to prove that resources are never permanently "lost" inside contracts.
1. Each owner of a linear resource can retire them in implementation-dependent ways. For example, they could declare a container to hold "dead" instances, and then have no code that removes instances from the container.
2. Obsidian could provide a built-in container (the "trash") that takes a supertype of all resources. The container would have a `put` method but no `get` method.
3. Unrestricted destruction would defeat a big part of the point of linearity, but I'm including this option here just for completeness.

### Ownership transfer and residual access ###
In an ownership model, ownership transfer occurs when a linear object is passed by method invocation. 

### Mutability and typestate guarantees ###
The holder of a reference to an object whose state is mutable though other references cannot have typestate guarantees regarding that object. Thus, we have the following approaches:
1. Typestate is only available when the compiler can prove that the object is uniquely referenced.
2. Typestate is only available when the compiler can prove that the object is immutable or uniquely referenced.
3. Add immutability declarations to the language. Typestate is only available when the compiler can prove that the object is declared immutable or is uniquely referenced.
4. Distinguish between mutability within states and state changes when doing any of the above options.
5. Permit dynamic freezing in a particular subset of states; provide matching typestate guarantees (this is safe because of dynamic enforcement).


## Examples ##
Some transactions are abbreviated to show just the interfaces.

### Example 1: simple ownership transfer ###
````
resource contract Money {…}
contract Bank {
    transaction deposit (Money m); // takes ownership of argument
    transaction withdraw (int amount) returns Money;
}
````

### Example 2: need unowned references ###
````
resource contract Money {…}
resource contract LotteryTicket {…}

contract Lottery {
    transaction buyTicket (Money m) returns LotteryTicket;
    
    // checking whether a ticket won does not transfer ownership, but borrowing would work here too
    transaction checkWon (unowned LotteryTicket t) returns boolean; 
    
    transaction redeemTicket (LotteryTicket t) returns Money; // returns zero-value Money if ticket did not win
}
````

### Example 3: resource creation ###
````
resource contract Money {…}
resource contract LotteryTicket {…}

contract Lottery {
    Money pool;
    
    transaction buyTicket (Money m) returns LotteryTicket {
        // <check to make sure m is the right amount; otherwise, throw an exception>
        pool = pool.merge(m);
        
        // Without path-dependent types, t could be redeemed in the wrong instance of Lottery!
        LotteryTicket t = new LotteryTicket();
        return t;
    }
}
````

### Example 4: resource creation restrictions ###
The restrictions interact closely with the path-dependency design questions. The questions of destruction are likely parallel to creation (except for issues of the Trash) and therefore probably not worth enumerating separately.
````
resource contract Money {…}

contract Bank {
    dependent type BankMoney is kind of Money;
    
    transaction printMoney() returns BankMoney {
        return new BankMoney();
    }
    
    transaction printOtherMoney (Bank otherBank) returns otherBank.BankMoney {
        // In commonly-used OOP languages, the equivalent to this might be allowed. But it seems clear that this should be rejected.
        // e.g. in Java and C++, instances of classes can see each other's private fields.
        return new otherBank.BankMoney(); // COMPILE ERROR: can't create new otherBank.BankMoney outside otherBank
    }
}

contract Client {
    Bank b = new Bank();
    b.BankMoney m = new b.BankMoney(); // COMPILE ERROR: cannot create new b.Money outside  b
}
````



### Example 5: improper usage of unowned references
````
resource contract Money {…}
resource contract LotteryTicket {…}

contract Lottery {
    Money pool;
    
    transaction buyTicket (Money m) returns LotteryTicket {
        pool = pool.merge(m);
        sendMoney(m); // COMPILE ERROR: m is an unowned reference
    }
}
````

