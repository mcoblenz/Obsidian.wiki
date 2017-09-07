# A permissions tutorial
There are two kinds of contracts: resource contracts and non-resource contracts. The latter is the default; resource contracts are declared with the `resource` keyword. For example:

```
resource contract Money {
  int amount;
}
```

Or:
```
contract Student {
  flavor Enrolled {
  }
  flavor Graduated {
  }

  transaction graduate () available in Enrolled {
    ->Graduated();
  }  
}
```

Our university only has room for one student. The registrar might be implemented like this:

```
contract Registrar {
  Student.Enrolled s;
}
```

There may be other contracts that also reference the same student, however. Because the student might graduate, and the Registrar is responsible for changing the graduation status, all the other references to the Student cannot depend on whether the student is still enrolled:
```
contract StudentClub {
  Student member;
}
```

The Registrar cannot give anyone else references to a student that guarantee the student is still enrolled because the registrar reserves the right to change the student. However, it can give out `readonly` references that do not guarantee flavor:

```
contract Registrar {
  Student.Enrolled s;

  transaction getStudentReadonly() returns readonly Student // OK
  {
    return s;
  }

  transaction getStudent() returns Student.Enrolled // COMPILE ERROR
  {
    return s;
  }
}
```

Another option is to not guarantee flavor. Here, the Registrar does not know what kind of Student it has. In that case, there may be many references to the same Student, each of which allows mutation.
 ```
contract Registrar {
  Student s;

  transaction getStudentReadonly() returns readonly Student // OK; 
  {
    return s;
  }

  transaction getStudent() returns Student // OK
  {
    return s;
  }
}
```

For resources, the situation is similar except that there is always exactly one reference that includes flavor. All other references must be readonly; those references can be used to get information about the contract instance but cannot be used to modify it.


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
