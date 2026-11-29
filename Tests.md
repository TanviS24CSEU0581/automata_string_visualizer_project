## Testing and Validation

The application was tested using different DFA and NFA inputs to verify correct acceptance, rejection, and input validation. The following test cases were performed to check the correctness of the implementation.

### Test Cases

| Test ID | Test Input / Condition | Expected Result | Actual Result |
|---|---|---|---|
| T01 | DFA ending-in-1; input: `1011` | Accepted; trace: q0 → q1 → q0 → q1 → q1 | Final state q1 ∈ F; input accepted. |
| T02 | Same DFA; input: `1010` | Rejected | Final state q0 ∉ F; input rejected. |
| T03 | NFA sample; input: `11` | Accepted; active set ends at {p0, p1, p2} | Final active set contains p2 ∈ F; input accepted. |
| T04 | DFA input contains invalid symbol `2` | Validation error | Input character not in alphabet triggers an error message. |
| T05 | DFA transition missing for a state-symbol pair | Validation error | `validate()` identifies and reports the missing transition. |
| T06 | Empty string; start state q0 is not final | Rejected | No input iterations occur; q0 ∉ F. |
| T07 | NFA input `0` from p0, with no final state reachable | Rejected | Active set remains {p0}; it does not intersect with {p2}. |
| T08 | Invalid start state | Validation error | `validate()` checks whether the start state belongs to the set of states. |

### Testing Outcome

All 8 test cases produced the expected results.

- **Acceptance testing:** Verified that valid DFA and NFA strings are accepted correctly.
- **Rejection testing:** Verified that strings ending in non-final states are rejected.
- **Input validation:** Checked invalid alphabet symbols, missing transitions, and invalid start states.
- **Edge-case testing:** Verified the handling of empty-string input and NFA state transitions.
