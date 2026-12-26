# The two examples, step by step

[Back to the README](../README.md)

Both are in [`DFA.java`](../src/test/DFA.java), ready to run.

## Roman numerals

This DFA validates a simplified set of Roman numerals.

![Transition table](../romanNumber.png)

```java
// Define the alphabet for Roman numerals
String[] romanAlphabet = {"I", "V", "X", "L", "C", "D", "M"};

// Define the state transition table
State[] romanStates = {
    new State(new int[]{1, 2, 3, 4, 5, 6, 7}, false),
    new State(new int[]{8, 9, 9, -1, -1, -1, -1}, true),
    new State(new int[]{1, -1, -1, -1, -1, -1, -1}, true),
    new State(new int[]{1, 2, 10, 11, 11, -1, -1}, true),
    new State(new int[]{1, 2, 3, -1, -1, -1, -1}, true),
    new State(new int[]{1, 2, 3, 4, 12, 13, 13}, true),
    new State(new int[]{1, 2, 3, 4, 5, -1, -1}, true),
    new State(new int[]{1, 2, 3, 4, 5, 6, 14}, true),
    new State(new int[]{9, -1, -1, -1, -1, -1, -1}, true),
    new State(new int[]{-1, -1, -1, -1, -1, -1, -1}, true),
    new State(new int[]{1, 2, 11, -1, -1, -1, -1}, true),
    new State(new int[]{1, 2, -1, -1, -1, -1, -1}, true),
    new State(new int[]{1, 2, 3, 4, 13, -1, -1}, true),
    new State(new int[]{1, 2, 3, 4, -1, -1, -1}, true),
    new State(new int[]{1, 2, 3, 4, 5, 6, 15}, true),
    new State(new int[]{1, 2, 3, 4, 5, 6, -1}, false)
};

// Create and test the automaton
DFAutomaton roman = new DFAutomaton(romanAlphabet, romanStates);
System.out.println("Is 'XVI' a valid roman number?: " + roman.isAccepted("XVI")); // true
System.out.println("Is 'IIII' a valid roman number?: " + roman.isAccepted("IIII")); // false
```

## Numbers

This DFA validates numeric constants, including integers, decimals, and scientific notation (e.g., `1.5E-2`).

```java
// Define the alphabet for numeric constants
String[] numAlphabet = {"1234567890", ".", "E", "+-"};

// Define the state transition table
State[] numStates = {
    new State(new int[]{2, 7, -1, 1}, false),
    new State(new int[]{2, 7, -1, -1}, false),
    new State(new int[]{2, 3, 4, -1}, true),
    new State(new int[]{3, -1, 4, -1}, true),
    new State(new int[]{6, -1, -1, 5}, false),
    new State(new int[]{6, -1, -1, -1}, false),
    new State(new int[]{6, -1, -1, -1}, true),
    new State(new int[]{3, -1, -1, -1}, false)
};

// Create and test the automaton
DFAutomaton numeric = new DFAutomaton(numAlphabet, numStates);
System.out.println("Is '.E2' a valid numeric constant?: " + numeric.isAccepted(".E2")); // false
System.out.println("Is '1.5E-2' a valid numeric constant?: " + numeric.isAccepted("1.5E-2")); // true
System.out.println("Is '1.E' a valid numeric constant?: " + numeric.isAccepted("1.E")); // false
```
