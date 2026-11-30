# Type Systems and Memory Reflection - Wyatt Rose

**Co-leaders:** Michael Pelitera and Wyatt Rose

**Team:** CPSC 332 – Team B

In [Module 3](module3.md), we used a while loop to allow users to correct invalid mileage readings. [In Module 4](module4.md),
we proposed using Java classes to handle our validation rules. For this module, we plan to use dynamic typing for user inputs while allowing Java to
manage memory automatically.

## Type System
Our language would use dynamic typing because users can enter different types of information, such as numbers, text, or blank values.
We would also use strong typing to prevent incorrect data types from passing validation. For example, our type(mileage, number); 
command would check if the value is a number before allowing it to reach the range check.

This would allow us to keep our existing required, type, and validate commands without needing to declare a fixed type for every variable.
The Java evaluator would still use static types internally to handle our validation rules.

## Our Memory management
We would use automatic memory management through Java instead of requiring users to allocate or free memory themselves.
In our Module 3 mileage program, the mileage variable changes each time the user enters a new reading.

<img width="702" height="476" alt="image" src="https://github.com/user-attachments/assets/47bece5b-04e1-419f-9c5b-a9ade6d0820e" />

The runtime would manage these values along with any temporary error messages created during validation.
Once the program finishes, local variables would go out of scope and Java could clean up objects that are no longer needed.
This would allow us to keep memory management simple without needing to add additional commands to our language.

## Memory Example
The diagram below shows how our language would store and validate a mileage reading.

If the user enters text instead of a number, the type check fails and the program asks for a new reading.
The new input replaces the previous value in memory, and the validation checks run again. Once all checks pass, the mileage is accepted.
Java would manage the memory automatically without requiring the user to manually allocate or free it.
