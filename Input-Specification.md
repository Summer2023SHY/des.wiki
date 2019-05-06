# Finite State Automata

An automaton should be passed to DESwiz using standard JSON format, which is
read in by standard python functions. Below is an example of the precise format
required, where lines starting with '//' are comments and should not be part of
the final specification.

Note that the states `q1, q2, q3` and events `a, b, c` are placeholders.

```
{
  // Firstly, describe the states in the automaton
  "states": {

    // All of the states
    "all": ["q1", "q2", "q3"],

    // Initial state(s)
    "initial": ["q1"],

    // Define which are marked, which is used as a secret state for opacity
    // problems.
    "marked": ["q1"],

    // Define which are bad, if any
    "bad": ["q1"]
  },

  // Secondly, describe the alphabet of events
  "events": {

    // Within this, we list all events defined (does not include epsilon by
    //   default)
    "all": ["a", "b", "c"],

    // Define which are controllable (must be a subset of "all")
    // This is a list of lists, with one entry for each player in the system
    "controllable": [
      ["a", "b"]
    ],

    // Define which are observable (must be a subset of "all")
    // This is a list of lists, with one entry for each player in the system
    "observable": [
      ["a", "b", "c"]
    ],

    "attacker": ["a", "b"]
  },

  // Thirdly, describe the transitions function delta
  "transitions": {

    // List all of the transitions
    "all": {
      "q1->a": ["q2"], // Indicates q1 has an a transition to q2
      "q2->a": ["q3", "q4"] // Multiple states indicates nondeterminism
    },

    // Define which are bad, if any
    "bad": {
      "q1->a": ["q2"]
    }
  }
}
```

Note that the above **must be valid JSON** for the code to run properly. If you
want to verify your JSON, try using https://jsonlint.com/.

# *Leaking Secrets* (Ricker, Marchand, \& Keroglou, 2019)

## Arena Specification

In order to create an arena as specified in *Leaking Secrets*, the same input defined above is necessary. Note the following:

- "controllable" should be an empty array
- "observable" should have two arrays inside of it, representing the first and second agent's view, respectively.

```
"observable": [
  ["a", "b", "c"],
  ["a", "b"]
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