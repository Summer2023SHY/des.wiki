This page outlines how input and output works specifically for the arena used in *Leaking Secrets* (Ricker, Marchand, \& Keroglou, 2019).

# Input Specification

In order to create an arena as specified in *Leaking Secrets*, the default automaton input is necessary [(click here for details)](https://github.com/gzinck/des/wiki/Input-Specification). Note the following:

- "controllable" should be an empty array (it will be ignored)
- "observable" should have three arrays inside of it, representing the controller's, first agent's, and second agent's view, respectively.

```
"observable": [
  ["a", "b", "c", "d"],
  ["a", "b", "c"],
  ["a", "b", "d"]
]
```

- "attacker" is the observable alphabet for the controller that will be working with the system. This is a misnomer, but it makes the definition different from other possible inputs.
- "marked" should have two arrays inside of it, representing the first and second agent's secrets, respectively. The first agent would therefore be looking to identify when the system is in a subset of the second array and vice versa.

```
"marked": [
  ["q1", "q2", "q3"],
  ["q4", "q5"]
]
```

# Arena Format

In addition to the regular pieces in the input format for an automaton, there is also a section within states for `v1` and `v2`, which are the two state sets of the arena (states held in either of them are also present in `all`).

Furthermore, the transitions section also has `v1` and `v2` sections for the transitions from states in the two state sets, respectively (transitions held in either of them are also present in `all`).