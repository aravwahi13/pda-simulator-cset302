# Pushdown Automata Simulator

**Course:** CSET302 — Automata Theory and Computability  
**Faculty:** Mr Bhupendr Kumar  
**Tutorial Batch:** 50

This is our course project for CSET302. We built a small browser-based Pushdown Automata (PDA) simulator so that a PDA run is easier to follow than it is on paper. Instead of only showing Accepted or Rejected, the simulator also shows the state, unread input, and stack after every move.

## Team

| Name | Enrollment No. |
| --- | --- |
| Amarjeet Kashyap | S24CSEU1968 |
| Payal Kaushik | S24CSEU1669 |
| Arav Wahi | S24CSEU1949 |
| Sahil Yadav | S24CSEU1559 |

## What the simulator does

The simulator takes a PDA definition and an input string. It explores the possible PDA moves using breadth-first search, then displays one shortest accepting path when the input is accepted. In simple terms, it makes the stack operations visible instead of leaving them hidden in a transition diagram.

Included preset examples cover:

- `aⁿbⁿ`
- balanced parentheses
- even palindromes (`wwᴿ`)
- strings with an equal number of `a` and `b`
- `aⁿb²ⁿ`

There is also a Custom option for entering your own PDA transitions.

## Running the project

No installation is needed.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Select a preset, enter an input string, and press **Run PDA**.
4. Use **Previous** and **Next**, or select a trace row, to inspect individual configurations.

The app is written in plain HTML, CSS, and JavaScript, so it can also be used without a development server.

## Custom transition format

Write each transition in this form:

```text
state,input,top -> newstate,push
```

Use `e` for epsilon. The push string is written with the top-most stack symbol first. Acceptance can be checked either by reaching a final state or by emptying the stack.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Complete PDA simulator interface and logic |
| `CSET302_PDA_Simulator_Report.docx` | Detailed project report |
| `CSET302_PDA_Simulator_Presentation.pptx` | Class presentation |

## Notes and limitations

- Input symbols and stack symbols are treated as single characters.
- The search is limited to 4,000 configurations and a stack depth of 60. This avoids a browser freeze on PDA definitions with endless epsilon moves.
- For non-deterministic PDAs, the simulator displays one shortest accepting run. It does not try to draw every possible branch.

## Example to try first

Choose the `aⁿbⁿ` preset and enter `aabb`. The expected result is **Accepted**. The trace shows two pushes for the `a`s and two matching pops for the `b`s.
