Test ID	Test input / condition	Expected result	Actual result (code-level verification)	Evidence / status
T01	DFA ending-in-1; input 1011	Accepted; trace q0→q1→q0→q1→q1	Final state q1 ∈ F; accepted.	DFA accepted output and trace
T02	Same DFA; input 1010	Rejected	Final state q0 ∉ F; rejected.	DFA rejected output and trace
T03	NFA sample; input 11	Accepted; active set ends {p0,p1,p2}	Final active set contains p2 ∈ F; accepted.	NFA active states and accepted output
T04	DFA input contains symbol 2	Validation error	Input character not in alphabet triggers st.error.	Invalid alphabet symbol error
T05	DFA transition missing for a state-symbol pair	Validation error	validate() adds a missing-transition error.	Missing transition error
T06	Empty string; start state q0 is not final	Rejected	No input loop iterations; q0 ∉ F.	Empty-string rejected output
T07	NFA input 0 from p0 with no final state reachable	Rejected	Active set remains {p0}; it does not intersect {p2}.	NFA rejected output
T08	Invalid start state	Validation error	validate() checks start membership in states.	Invalid start-state error
<img width="468" height="274" alt="image" src="https://github.com/user-attachments/assets/531b2f7c-fe6c-47fe-ba53-9c5ed5c5b873" />
