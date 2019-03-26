# **Problem Statement**
_You must write a program in the Python programming language that can build a non-deterministic finite automaton (NFA) from a regular expression, and can use the NFA to check if the regular expression matches any given string of text. You must write the program from scratch and cannot use the **re** package from the Python standard library nor any other external library._

# **Non-Deterministic Finite Automaton**
In Graph Theory, there are two types of finite automaton: **Deterministic Finite Automaton (DFA)** and **Non-Deterministic Finite Automaton (NFA)**.

In automata theory, a finite state machine is called a Deterministic Finite Automaton, if:
* each of its transitions is uniquely determined by its source state and input symbol, and
* reading an input symbol is required for each state transition.

A Non-Deterministic Finite Automaton does not need to obey these restrictions.

Both DFAs and NFAs only recognize regular languages. Thompson's Construction is an algorithm for compiling a regular expression to an NFA that can efficiently perform pattern matching on strings. 



