We plan to support some form of linearity in Obsidian so that we can provide static guarantees regarding creation and destruction of resources.

### Creation ### 
Creation of resources may need to be restricted. For example, a Treasury contract can print money, but only the Treasury has this ability. Though others may hold money, money cannot be created or duplicated outside the Treasury contract. Even within the Treasury, we may want to guard against accidental creation or duplication of money.

### Destruction ###
In traditional OOP languages, references to important resources can be dropped, causing those resources to be garbage-collected. We will guard against this in Obsidian by preventing resource-type objects from being destroyed accidentally. However, they can be disposed of permanently by sending them to the Trash. In the above Treasury example, anyone can intentionally throw money away, but presumably only the Treasury will do this intentionally. All contracts will be protected from accidental loss of resources.

