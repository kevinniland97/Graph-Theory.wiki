# **Non-Deterministic Finite Automaton**
In Graph Theory, there are two types of finite automaton: **Deterministic Finite Automaton (DFA)** and **Non-Deterministic Finite Automaton (NFA)**.

In automata theory, a finite state machine is called a Deterministic Finite Automaton, if:
* each of its transitions is uniquely determined by its source state and input symbol, and
* reading an input symbol is required for each state transition.

A Non-Deterministic Finite Automaton does not need to obey these restrictions.

Both DFAs and NFAs only recognize regular languages. Thompson's Construction is an algorithm for compiling a regular expression to an NFA that can efficiently perform pattern matching on strings. 

***

# **What is a regular expression?**
A regular expression is a string containing a series of characters, some of which may have a special meaning. For example, the three characters _**.**_, _**|**_, and **_*_** have the special meanings concatenate, or, and Kleene star respectively. For example, the regular expression _**0.1**_ means a _**0**_ followed by a _**1**_, _**0|1**_ means a _**0**_ or a _**1**_, and _**1***_ means any number of 1’s.


