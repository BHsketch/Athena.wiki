# The Abstract syntax tree (AST)  structure:

## What an AST is and why we might want to make one when implementing a compiler.
So ultimately, our compiler's first module, whatever that may be, must convert the code written in the input file to such a form (an intermediate form), that if we were to put the language grammar and the intermediate form side by side, and directly compare, it would be "easy" to figure out where the mistakes are in the code (i.e. where does it not follow the language grammar).
We do the same thing when we convert a sentence to its parse tree; however, we won't exactly be creating a parse tree, since that doesn't ensure that it is easy to spot errors. This is best depicted by an example:
When we think of a simple addition expression, a+b, in our code, we might draw a picture something like this:

```
			+
		   / \
		  a   b
```

And this makes sense, except this is not what is created if we directly make a parse tree, which would contain non-terminals like 'expr', 'term', 'factor', 'op', 'id', 'num' and after building a big tree of these, the leaves are finally what we need, that is a, + and b. (try to draw the tree yourself, the grammar is given in the project overview).
All these non-terminals that make up the inner nodes of our tree are more or less redundant when it comes to detecting errors, because the only info we need at the parsing stage is what the operator is, the nature of the children (is it an id or a literal) and the type of the value the children represent (which we can fetch from the symbol table). The only time we need to create a new ***tree node type*** is when that operator has completely different criterions for what a valid expression using those operands is. So for example, we will need a new type of node for a relational operator.
One might quesiton then, why those non-terminals even exist in the grammar if they are redundant. The job of those non-terminals is simply to
1. Ensure that expressions follow the grammatical rules for what an expression is.
1. Implement a precedence order on the operators.

