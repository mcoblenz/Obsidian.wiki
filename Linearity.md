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
- Under what circumstances can a resource be mutated?
- Under what circumstances is typestate available?

### User-visible name options ###
1. `resource` emphasizes the notion that these should not be created or destroyed improperly.
2. `owned` makes the ownership aspect clear and offers an opportunity to specify the ownership relation.
The relationship with ownership types is potentially a cause for confusion among readers of our papers, but we can clarify this in the text. Ownership types are not in sufficiently broad use that this is likely to confuse any real users.

We should reserve `managed` for a separate (future) feature, in which some kind of registry tracks who owns each instance of a given resource.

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