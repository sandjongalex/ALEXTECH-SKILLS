# Boolean Algebra and Karnaugh Maps

## Boolean operators

- NOT A: complement of A.
- A AND B: 1 only when both inputs are 1.
- A OR B: 1 when at least one input is 1.
- XOR: 1 when inputs differ.
- XNOR: 1 when inputs are equal.

## Essential identities

- Identity: A + 0 = A; A · 1 = A.
- Null: A + 1 = 1; A · 0 = 0.
- Idempotent: A + A = A; A · A = A.
- Complement: A + A' = 1; A · A' = 0.
- Involution: (A')' = A.
- Commutative: A+B = B+A; AB = BA.
- Associative: (A+B)+C = A+(B+C); (AB)C = A(BC).
- Distributive: A(B+C)=AB+AC; A+BC=(A+B)(A+C).
- Absorption: A+AB=A; A(A+B)=A.
- De Morgan: (AB)'=A'+B'; (A+B)'=A'B'.

## Canonical forms

- Sum of products (SOP): OR of product terms.
- Product of sums (POS): AND of sum terms.
- A minterm corresponds to one truth-table row where output is 1.
- A maxterm corresponds to one truth-table row where output is 0.

State the variable order used for minterm/maxterm numbering.

## Karnaugh map rules

- Arrange row/column labels in Gray-code order: adjacent cells differ by one bit.
- Group 1, 2, 4, 8, ... cells for SOP minimization; group 0s for POS minimization.
- Groups may wrap around edges and overlap when that reduces the expression.
- Use the largest valid groups that cover all required cells.
- Every group must contain a power-of-two number of adjacent cells.
- Don't-care cells may be included when they simplify the result, or ignored.
- Explain which variable(s) remain constant in each group.
- Verify the final expression against the original truth table.

Never present a Karnaugh map without defining variable order and Gray-code labels.
