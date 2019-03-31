# **Operators**
For this project, I first started researching how each of the operators (+, ?, *, ., |) worked and what effect they had on strings that contained them. Below is a summary of what each operator does:

***

## Plus operator (+)
In mathematical logic and Computer Science, the Plus operator is a unary operation, either on sets of strings or on sets of symbols or characters. The application of the Plus operator to a set S is written as S+. It is widely used for regular expressions, where it means _**"one or more"**_.

For example, if the you had an infix of "ca+r", it would match "caaaaaaaaaaar", "car", but not "cr"

![+ operator diagram](https://github.com/kevinniland97/Graph-Theory/blob/master/screenshots/Capture8.PNG)

## Question mark operator (?)
In mathematical logic and Computer Science, the Question mark operator is a unary operation, either on sets of strings or on sets of symbols or characters. The application of the Question mark operator to a set S is written as S?. It is widely used for regular expressions, where it means _**"zero or one"**_.

For example, if you had an infix of "ca?r", it would match only "car" or "cr", but not "caar" or anything else.

![? operator diagram](https://github.com/kevinniland97/Graph-Theory/blob/master/screenshots/Capture6.PNG)

## Kleene star operator (*)
In mathematical logic and Computer Science, the Kleene star operator is a unary operation, either on sets of strings or on sets of symbols or characters. The application of the Kleene star operator to a set S is written as S*. It is widely used for regular expressions, which is the context in which it was introduced by Stephen Kleene to characterize certain automata, where it means _**"zero or more"**_.

For example, if you had an infix of "fo*", it would match "f", "fo", "foo", and so on.

![* operator diagram](https://github.com/kevinniland97/Graph-Theory/blob/master/screenshots/Capture7.PNG)

## Concatenation operator (.)
In mathematical logic and Computer Science, the Concatenation operator is a unary operation, either on sets of strings or on sets of symbols or characters. The application of the Concatenation operator to a set S and set T, where S = {a, b, c} and T = {d, e, f} is written as S.T. It is widely used for regular expressions, where it means _**""**_. Therefore, the set S.T can be represented as {ad, bd, bf, ce, etc.}.

For example, if you had an infix of "a.b", it would match "ab" but not "a", "b", or "abbbb", and so on.

![. operator diagram](https://github.com/kevinniland97/Graph-Theory/blob/master/screenshots/Capture4.PNG)

## Alternation operator (|)
In mathematical logic and Computer Science,, the Alternation operator is a unary operation, either on sets of strings or on sets of symbols or characters. The application of the Alternation operator to a set S and set T, where S = {a, b, c} and T = {d, e, f} is written as S|T. It is widely used for regular expressions, where it means _**""****_. Therefore, the set S|T can be represented as {a, d, e, b, etc.}.

For example, if you had the infix "Lo(g|i)c", it would match either "Logc" or "Loic".

![| operator diagram](https://github.com/kevinniland97/Graph-Theory/blob/master/screenshots/Capture5.PNG)

***

# **Relation to other algorithms**
Thompson's is one of several algorithms for constructing NFAs from regular expressions; an earlier algorithm was given by [McNaughton and Yamada](https://ieeexplore.ieee.org/document/5221603). Converse to Thompson's construction, [Kleene's algorithm](https://www.revolvy.com/page/Kleene%27s-algorithm) transforms a finite automaton into a regular expression.

[Glushkov's construction algorithm](https://ipfs.io/ipfs/QmXoypizjW3WknFiJnKLwHCnL72vedxjQkDDP1mXWo6uco/wiki/Glushkov's_construction_algorithm.html) is similar to Thompson's construction, once the ε-transitions are removed.

# **Further reading**
* The Shunting Yard Algorithm: http://www.oxfordmathcenter.com/drupal7/node/628
* Regular Expression Matching: https://swtch.com/~rsc/regexp/regexp1.html (Diagrams shown above were gotten from this website)
* Thompson's Construction: https://www.cs.york.ac.uk/fp/lsa/lectures/REToC.pdf