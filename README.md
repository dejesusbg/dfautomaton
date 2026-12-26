<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="dfautomaton">
  </picture>
</h1>

<p align="center"><b>Teach a tiny machine to say yes or no to a text.</b><br>A finite automaton, in Java.</p>

<p align="center">
  <img src="romanNumber.png" width="560" alt="The table of the machine that reads Roman numerals. Each row is a state, and each column is a letter.">
</p>


A finite automaton reads a text one letter at a time. Each letter moves it to another state. If it ends in a good one, it says yes.

You give it a table, and it does the reading.

## What the examples can tell

**If it's a Roman numeral:**

| Text | Answer |
|---|---|
| `XVI` | Yes |
| `MMXXVI` | Yes |
| `IIII` | No |
| `VX` | No |

**If it's a number:**

| Text | Answer |
|---|---|
| `-3.14` | Yes |
| `1.5E-2` | Yes |
| `1..2` | No |
| `.E2` | No |

## Get it

You need [Java](https://adoptium.net). Then:

```sh
git clone https://github.com/dejesusbg/dfautomaton.git && cd dfautomaton/src
javac automaton/*.java test/*.java
java test.DFA
```

It tries `XVI`, which is a Roman numeral, and `.E2`, which isn't a number:

```
Is a valid roman number?: true
Is a valid numeric constant?: false
```

## How to make your own

This one says yes to texts with an even number of `a`:

```java
String[] alphabet = {"a", "b"};

State[] states = {
    new State(new int[]{1, 0}, true),   // even so far
    new State(new int[]{0, 1}, false),  // odd so far
};

DFAutomaton even = new DFAutomaton(alphabet, states);
even.isAccepted("abba");  // true
even.isAccepted("ab");    // false
```

1. **Write the alphabet.** Letters that do the same can go together, like `"0123456789"`.
2. **Write one `State` for each situation.** Its numbers say which state comes next for each letter. Use `-1` for "this can't happen".
3. **Say `true`** if the text can end there. It always starts in the first state.

## Questions

**Does it know every Roman numeral?** Almost. From 1 to 3,999 it only misses `MMM`. It's also a bit too kind: it accepts a few that aren't real, like `VIV`.

**Why not use a regular expression?** You should, in a real project. This is for seeing what happens inside one.

**Why do I get a `NullPointerException`?** One of your states has too many numbers, or too few. Each state needs exactly one for each part of the alphabet.

## Want to help?

You can [see the two examples step by step](docs/details.md), or [open an issue](https://github.com/dejesusbg/dfautomaton/issues) if you find a mistake.

[MIT license](LICENSE)
