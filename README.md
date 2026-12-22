1. What is the difference between extends and implements?
2. Why is Invoice not a subclass of Product? Why can both Book and Invoice implement Printable?
3. Why does Java reject first.calculatePrice() when first is declared as Printable?
4. How does the loop in DisplayService select the correct method for each object?
5. What error did you observe when you removed the interface method from Invoice, and why?
6. Why could you add Customer without modifying DisplayService?


1. Extend is used to inherit from a super class and is a "is-a" relationship between them.
Implement defines a contract that implementing classes agree to satisfy and a java class can implement more than one interface 

2. Invoice not a subclass of Product as product referees to an item or item category being sold and invoicer is not a product so interface is used,they both implement printable as they have their own method to display the data appropriate to its own use.

3. IT is rejected as the reference are different and the Printable interface doesn't have a calculatePrice function.

4.

5. When the method was removed intellij showed an error stating that it should declare getDisplayText() or implement it from Printables.

6. It works as Customer has its own @override getDisplayText() function declared.