# Alternative Paradigms Reflection – Michael Pelitera

**Co-leaders:** Michael Pelitera and Wyatt Rose

**Team:** CPSC 332 – Team B

In the inspection apps I maintain, a blank field and a recorded zero mean different things. Our [Module 3 mileage program](../Module3/vehicle-check.txt) makes that distinction each time the user enters a reading. On an inspection form, I would run those checks when the user selects **Save**.

## Event-driven validation

Suppose someone enters `500001` and selects **Save**. The form's event handler would pass the reading to our [proposed Java evaluator](module4.md), which would run the same three checks in order.

```text
required(mileage);
type(mileage, number);
validate(mileage, 0, 500000);
```

The reading is present and numeric, so the user would see one range error. If they clear the field to enter `0`, checking every keystroke could show a required-field error halfway through the correction. On the next **Save**, the form would clear the old message and the evaluator would accept zero. Saving a blank field would still produce the required-field message.

The next click gives the user another attempt, just as the loop does in the console example. Keeping the event handler in the form lets us use the same validation commands in both places.

## Concurrent processing

We need to know the mileage is a number before comparing it with the limits. Running those checks on separate threads would add work just to keep them in order.

If we expand the [Module 5 example](module5.md) to import multiple vehicles, the evaluator could check independent records in parallel. Each task would keep its own errors. If the second record finishes first, the evaluator would still report the results in the original file order so the user can match each error to the right row.

## Logic programming

The [range function we proposed in Module 7](module7.md) would accept `119000`. If the last inspection for the same vehicle showed `120000`, a rule could use those two facts to flag the decrease for review. The reading would still pass the range check.

We would leave an inference engine out of the first version. Our example checks one reading at a time, and we do not store past inspections. The three commands already tell us which check failed without requiring the user to trace how the evaluator reached its decision.
