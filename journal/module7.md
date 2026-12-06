# Procedures and Scope Reflection – Michael Pelitera

**Co-leaders:** Michael Pelitera and Wyatt Rose

**Team:** CPSC 332 – Team B

Our language will use functions to calculate validation results and procedures to carry out actions such as displaying them. This builds on the pure checks proposed in [Module 5](module5.md) and the [Module 6](module6.md) plan for dynamically typed inputs, static types inside the Java evaluator, and automatic memory management. We will keep the required, type, and range checks in that order, so only numeric readings reach a numeric range comparison.

## Procedures and function calls

We will define named functions and procedures at the top level. A function returns one value with `return`; a procedure performs its statements without returning a value. Calls must supply the expected number of arguments; a mismatch produces an error before the routine runs. We will evaluate arguments once, from left to right, before entering the called routine. The `&&` operator will short-circuit: if its left operand is false, the right operand is not evaluated.

Each call will create an activation record containing its parameters, local variables, and return address, which identifies where execution resumes. The caller waits while the routine runs, then continues when it returns. Returning removes that call's frame. Temporary objects become eligible for Java's garbage collection when they are no longer reachable.

We will allow direct recursion for small helper functions, with a call-depth limit that produces an error instead of allowing unchecked stack growth. Each recursive call gets its own frame and needs a base case. The list-based `countValid` example in Module 5 remains a future extension; our current mileage retry will continue to use a loop.

## Static scope

We will use static, or lexical, scope. A variable belongs to the block where it is declared, and name lookup follows the enclosing blocks in the source. An inner `let` declaration can shadow an outer name until the inner block ends. Assignment without `let` updates the nearest visible binding. Assigning to an undeclared name produces an error.

A top-level routine cannot read a caller's local variables unless they are passed as arguments. We will exclude dynamic scope, nested routine definitions, and closures from the initial design. This keeps a check's inputs explicit and avoids making its result depend on which routine called it.

## Parameter passing

We will pass scalar values by value. Assigning a different number, string, boolean, or missing value to a parameter changes only that routine's local binding. A pure range function returns a result without changing the reading or adding an error message. The evaluator remains responsible for recording failures, and the input loop clears earlier errors before the next attempt.

We will exclude pass-by-reference and pass-by-name. A validation check should not unexpectedly change the caller's reading, and evaluating an argument again whenever it is used would make input and other side effects harder to follow. In Java, object references are also passed by value; copying a reference does not copy the object. Our evaluator must therefore keep rule configuration private and avoid changing input objects during a pure check.

## Annotated example

This proposed syntax uses known numeric values so the example can focus on calls and scope. User input still goes through the required and type checks before the range check.

```text
function inRange(value, minimum, maximum) {
    return value >= minimum && value <= maximum;
}

procedure showMileageResult(value) {
    let accepted = inRange(value, 0, 500000);
    print(accepted); // This procedure displays the function's result.
}

main() {
    let mileage = 120000;
    showMileageResult(mileage); // true; value is local to the call.

    {
        let mileage = 500001; // Shadows mileage only in this block.
        showMileageResult(mileage); // false; above the inclusive limit.
    }

    print(mileage); // 120000; the outer binding is unchanged.
}
```

During the first check, the active calls are `main -> showMileageResult -> inRange`. The range function returns `true`, its frame is removed, and the procedure prints the result before returning to `main`. The three outputs are `true`, `false`, and `120000`.

## Design status

This entry documents our planned semantics. The [Module 2 ANTLR grammar](../Module2/Validation.g4) parses the three validation commands, and the [Module 3 EBNF](../Module3/control-flow.ebnf) describes the retry program. User-defined routines, `return`, comparison and `&&` expressions, calls used as values, and standalone nested blocks still need grammar and evaluator support. The lexer also needs to recognize and skip `//` comments. We will add those features before treating this example as an executable program.
