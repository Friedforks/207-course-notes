# Written design exercises

## Chapter 3, question 1

The account diagram translates to the declarations below. The method bodies are omitted here because the question asks for signatures. Each subclass constructor passes its starting balance to the superclass constructor.

```java
abstract class Account {
    protected double balance;
    public Account(double balance) { this.balance = balance; }
    public void deposit(double amount) { balance += amount; }
    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;
    public ChequingAccount(double balance) { super(balance); }
    public boolean withdraw(double amount) { /* implementation omitted */ }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;
    public SavingsAccount(double balance) { super(balance); }
    public boolean withdraw(double amount) { /* implementation omitted */ }
    public void addInterest() { /* implementation omitted */ }
}
```

The diagram for question 2 is in [vehicles-uml-starter.puml](../plantuml/exercises/vehicles-uml-starter.puml).

## Chapter 8, question 1

A catalogue lists physical copies. Each copy gets its own catalogue number so two copies of the same title can be lent independently. The library uses the member number to identify a member at login. The catalogue records new items at a librarian's request. A librarian can also ask a member account to clear its fee balance.

The candidate classes are Library, Catalogue, Member, Librarian, Item, Book, DVD, ReferenceOnlyItem and Hold. Title, catalogue number and member number are attributes. Three weeks and one week are loan-period values. A late fee can be a monetary balance on the member account because the specification only asks for waiving that balance. A hold needs its own record because it must survive the request and identify both the copy and the member in the queue.

The Borrowable interface describes the operations a circulating copy supports. Books and DVDs share checkout and hold handling through CirculatingItem and supply their own loan periods. A reference-only copy inherits the common catalogue data from Item. Member and Librarian have different responsibilities and the specification gives them no shared fields or operations, so they have independent classes. The [library diagram](../plantuml/exercises/library-uml-starter.puml) shows these decisions.

## Chapter 8, question 2

1. The library identifies the member by their member number. The catalogue looks up the selected copy by catalogue number.
2. The member requests a hold on that borrowable copy. The copy checks its current borrower.
3. If there is a current borrower, the copy creates a hold referring to the requesting member, adds it to the end of its queue, and returns the hold as confirmation. If the copy is available, the request ends without creating a hold.

Keeping the current borrower on the circulating copy makes checking availability and placing a hold a local operation. A separate loan register could answer the same question by looking up the copy's active loan. That design also supports borrowing history and due-date reports, at the cost of another lookup and coordination when checking out a copy.

## Chapter 8, question 3

**Reserve a study room.** The primary actor is the student. The student is signed in and has selected a room, date and time. Submitting the reservation request triggers the use case. Success means the room is reserved for this student for the requested interval and the student sees a confirmation.

1. The student requests the selected room for the selected interval.
2. The system checks for an overlapping reservation and reserves the room for the student if the interval is still available. Concurrent requests for the same room and interval can produce only one successful booking.
3. The system confirms the room, date and reserved interval to the student.

At step 2, if another student has already reserved an overlapping interval, the system reports that the room is unavailable and offers another selection. It creates no booking for the requesting student. If the selected interval has already started by the time the request arrives, the system explains that the start time has passed and asks for a future interval. No booking is created.

## Chapter 9, applying SOLID

An interface-typed field lets a manager invoke a worker without knowing its implementation, which supports dependency inversion. A generic algorithm that uses a bounded type parameter can accept another implementation of that bound without changes to the algorithm, illustrating the open/closed principle. A private field helps a class enforce its own invariant. Calling a superclass constructor initializes inherited state, although substitutability also requires the subclass to preserve the parent type's behavioural contract.

The example Report class violates the single responsibility principle. Changes to report content, file storage and email delivery have different causes. Keep content generation in Report, give file writing to a ReportFileWriter and let an email sender handle delivery. Both output classes can consume the same generated report.
