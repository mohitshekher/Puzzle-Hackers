# Week 1 Progress Report

**Name:** Mohit
**Project:** Puzzle Hackers (WiDS, UGAC IIT Bombay)

## 1. Reading: Huth & Ryan, *Logic in Computer Science*, Chapter 1

### 1.1 Declarative sentences
- A proposition is a declarative sentence that is either true or false, e.g. "every even number greater than 2 is a sum of two primes". Questions and commands are not propositions.
- Complex sentences are built from atomic propositions (p, q, r, ...) using connectives: negation (¬), conjunction (∧), disjunction (∨) and implication (→).
- Binding priority: ¬ binds tightest, then ∧ and ∨, then →. Implication is right-associative, so p → q → r means p → (q → r).

### 1.4.1 Meaning of the connectives
- Each atom gets a truth value T or F. A **valuation** (model) assigns a value to every atom, and the value of a formula is computed bottom-up from its parse tree.
- Truth tables for the connectives. The one that needs care is implication: p → q is false only when p is T and q is F. So "false implies anything" is true.
- A formula with n atoms has 2ⁿ rows in its truth table. This is why brute-force checking blows up quickly, and why smarter solvers are needed.

### 1.5.1 Semantic equivalence, satisfiability, validity
- φ and ψ are **semantically equivalent** (φ ≡ ψ) if they have the same truth value in every valuation. Examples: p → q ≡ ¬p ∨ q, De Morgan's laws, ¬¬p ≡ p, and distributivity of ∧ over ∨ (and the other way round).
- φ is **valid** (a tautology) if it is true in every valuation. φ is **satisfiable** if it is true in at least one valuation.
- Key link: φ is satisfiable if and only if ¬φ is not valid. So any validity question can be turned into a satisfiability question, which is exactly what a SAT solver answers.

### 1.5.2 Conjunctive normal form (optional section)
- A literal is an atom or its negation. A clause is a disjunction of literals. A formula is in **CNF** if it is a conjunction of clauses.
- A CNF formula is valid exactly when every clause contains some atom together with its negation. This test is easy, unlike checking satisfiability of CNF.
- Every formula can be converted to an equivalent CNF formula: remove →, push ¬ inwards to the atoms (negation normal form), then distribute ∨ over ∧. This can make the formula exponentially larger.
- CNF is the input format SAT solvers use (DIMACS), so this is the bridge to the rest of the project.

## 2. Python exercise notebook
I completed all 28 exercises in `python.ipynb`, and every check cell passes. Topics covered:
- Variables, types, arithmetic, comparisons and boolean logic
- Strings: indexing, slicing, `strip`/`split`, f-strings, type conversion
- Lists, nested lists (grids), tuples, sets and dictionaries
- `if`/`elif`, `for`/`while` loops, `break`, `enumerate`, nested loops
- Comprehensions, and the `[[0] * n] * n` aliasing pitfall
- Functions, default arguments, scope and recursion. Generating all 2ⁿ true/false settings recursively is the brute-force SAT idea.
- `itertools.combinations`, file reading and writing, `try`/`except`
- A tic-tac-toe winner checker and a "winning moves" finder, which is a first taste of search over game states

## 3. Takeaways
- Satisfiability is the central question: validity, equivalence and puzzle solving can all be phrased as "is there an assignment that makes this true?"
- Brute force over 2ⁿ assignments is easy to write, as in the `all_settings` exercise, but grows too fast to be practical. That motivates DPLL and the heuristics in the coming weeks.
- Putting constraints into CNF is the first step in handing a puzzle to a solver.

## 4. Next steps
- Finish the Section 1.7 exercises (1.1, 1.4 and 1.5).
- Install a SAT solver library (e.g. PySAT) and try encoding a small puzzle in CNF.
