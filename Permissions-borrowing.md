# Borrowing		

Consider the transaction signature `transaction t(R r)` where `R` is an `owned` type: that is, the reference to it behaves linearly. This signature is somewhat ambiguous: when the call to `t` is over, we can either return the right/obligation to use `r` to the caller, or the callee can keep this right/obligation. Up until this point, we have assumed the latter semantics in all cases: otherwise, there would be no way to transfer objects. However, it could be useful to support both by indicating additional information in the argument: for example, `transaction t(borrows R r)` vs. `transaction t(takes R r)`.		

In fact, the type annotations may need to be more sophisticated than this if we want to account for type-state. While it is inconsequential if `t` changes the type-state of `r` when the caller does not receive `r` back, this fact is important to soundness if `t` merely borrows `r`.		

Borrowing is not so useful with some types of resources: e.g. it doesn't make sense to "borrow" money since the only use for money is to spend it, which requires ownership of the money.		

A case where borrowing does make things cleaner is when linear tokens are used for authorizing transaction calls. For example:		

~~~~		
contract C {		
  contract OwnerToken {}		
  state HasMoney {		
    Money m;		
    /* only the owner can take out money */		
    transaction t(borrows OwnerToken t) returns Money {		
      ->NoMoney;		
      return m;		
    }		
  }		
  state NoMoney {}		
}		
~~~~		

This pattern has the advantage of making it statically clear to the caller whether they have authorization or not (one either invokes the transaction correctly with the `OwnerToken`, or not). It also possibly makes addresses unnecessary in the blockchain language itself, which simplifies things a bit. This pattern is bothersome to implement without borrowing though: in many cases, the authorizing token should be given back to the caller, but this must be done with return values if borrowing is not supported.		

Of course, adding borrowing adds additional complexity to a system that already presents several concepts that are likely new for the typical programmer.
