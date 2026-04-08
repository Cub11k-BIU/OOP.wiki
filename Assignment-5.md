# Logic Gates Interpreter & Simplification

In this assignment, we will delve into the magical world of logic. You will implement a system that can represent nested logical expressions (using variables and gates), evaluate their truth values, and simplify them mathematically.

This assignment makes heavy use of **Recursion**, the **Composite Design Pattern**, and **Exception Handling**.

**CRITICAL ARCHITECTURAL RULES:**

1. **NO instanceof allowed.**
2. **NO downcasting allowed (e.g., (And) myExpression).**

You must rely entirely on **Polymorphism** to achieve the required behavior. Submissions violating these rules will receive a 0.

## Part 1: The Expression Tree

### Introduction

Our goal is to represent logical expressions such as:

```
(~((T & (x | y))^x))
```

Where `T` is a value of "True", and the following symbols are used for logical operators:


| Symbol | Operator Name | Description                |
|--------|--------------|----------------------------|
| `~`    | not          | Logical NOT (negation)     |
| `\|`   | or           | Logical OR (disjunction)   |
| `&`    | and          | Logical AND (conjunction)  |
| `^`    | xor          | Logical XOR (exclusive or) |


Here, `x` and `y` are variables.

Note that this somewhat complicated expression is composed of atomic expressions which are either binary or unary, arranged in a tree structure. The expression itself is the root of the tree.

Unary operators perform an action with a single operand, while binary operators perform actions with two operands.

The leaf expressions are:

* `Var("x")` indicating that `x` is a variable.
* `Val(T)` or `Val(F)` indicating a logical constant.

**Variable name constraints:** A variable name must be a non-empty string of letters and digits beginning with a lowercase letter.

For those interested, a valid regex for the variable name would be: `[a-z][a-zA-Z0-9]*`

The unary expressions are:

* `Not(x)` indicating the negation of the value of x.

The binary expressions are:

* `Or(x, y)` indicating the "or" of `x, y`.
* `And(x, y)` indicating the "and" of `x, y`.
* `Xor(x, y)` indicating the "xor" of `x, y`.

Assuming we represent each of the atomic expressions as a Class of the same name that takes its arguments in the constructor, we can create the expression above in Java using:

```java
Expression e = new Not(
                  new Xor(
                     new And(
                        new Val(true),
                        new Or(
                           new Var("x"),
                           new Var("y")
                        )
                     ),
                     new Var("x")
                  )
               );
```

The tree is given below:

![expressionTree1](https://github.com/user-attachments/assets/9be3ef9a-365e-429c-921f-dbdf969b2cdc)


Note that all the nodes in the tree are expressions (according to the `Expression` interface):

![expressionTree](https://github.com/user-attachments/assets/a343bc41-4e5d-4ecd-a00b-26ec2be51386)


Similarly, we could represent `(x & y) ^ T` as:

```java
Expression e2 = new Xor(new And(new Var("x"), new Var("y")), new Val(true));
```

Once we have an expression, we would like to be able to:

* **Get a nice and readable string representation:**

```java
String s = e2.toString();
System.out.println(s);
```

Should print:

```
((x & y) ^ T)
```

* **Ask about the variables in the expression:**

```java
Set<String> vars = e2.getVariables();
for (String v : vars) {
   System.out.println(v);
}
```

Should print (order may vary):

```
x
y
```

* **Assign values to variables:**

```java
Expression e3 = e2.assign("y", e2);
System.out.println(e3);
// ((x & ((x & y) ^ T)) ^ T)
e3 = e3.assign("x", new Val(false));
System.out.println(e3);
// ((F & ((F & y) ^ T)) ^ T)
```

In the first `assign` the variable `y` was assigned the Expression `(x & y) ^ T`, while in the second `assign` the variable `x` was assigned the Expression `False`.
* **Evaluate its value for a given variable assignment to values:**

```java
Map<String, Boolean> assignment = new TreeMap<>();
assignment.put("x", true);
assignment.put("y", false);
Boolean value = e2.evaluate(assignment);
System.out.println("The result is: " + value);
```

Should print:

```
The result is: true
```

In this last example, we make use of the `java.util.Map` interface for mapping keys to values. We created a map called `assignment` mapping the value `"x"` to `True` and the value `"y"` to `False`, and then evaluated the expression `e2` with these values, resulting in (True And False) Xor True, which is True.

### Class Hierarchy

You should also implement the abstract base classes `BaseExpression`, `UnaryExpression` and `BinaryExpression`, and have the different expression classes inherit from them, according to the following hierarchy:

![uml](https://github.com/user-attachments/assets/44c43e80-71d0-4e84-be38-86f873d8034f)

* **Interfaces:** `Expression`
* **Abstract Base Classes:** `BaseExpression`, `UnaryExpression`, `BinaryExpression`
* **Concrete Classes:**: `Val` (holds a boolean), `Var` (holds a String name)
* Unary: `Not`
* Binary: `And`, `Or`, `Xor`, `Nand`, `Nor`, `Xnor`



### The Expression Interface

Your `Expression` interface must contain the following methods:

```java
import java.util.Map;
import java.util.Set;

public interface Expression {
    /** Evaluate the expression using the provided variable assignments. */
    Boolean evaluate(Map<String, Boolean> assignment) throws Exception;

    /** A convenience method. Like the evaluate(assignment) method above,
     * but uses an empty assignment. */
    Boolean evaluate() throws Exception;

    /** Returns the set of unique variables in the expression. */
    Set<String> getVariables();

    /** Returns a nice string representation of the expression. */
    String toString();

    /** Returns a new expression in which all occurrences of the variable 
     * 'var' are replaced with the provided expression. */
    Expression assign(String var, Expression expression);
    
    /** Returns a new expression using only Nand / Nor operations. */
    Expression nandify();
    Expression norify();

    /** Returns a simplified version of the current expression. */
    Expression simplify();
}

```

**Implementation Note on assign():**
When substituting a variable with a new expression via the `assign()` method, you do **not** need to create a deep copy of the provided expression. You can safely pass the exact same instance to replace every occurrence of the variable in the tree.

## Part 2: Evaluation and Exceptions

When evaluating an expression, we pass a `Map<String, Boolean>` containing the truth values for the variables.

```java
Expression e = new And(new Var("x"), new Val(true));
Map<String, Boolean> assignment = new TreeMap<>();
assignment.put("x", false);
Boolean result = e.evaluate(assignment); // Returns false

```

**The Parameterless evaluate():**
The empty `evaluate()` method is designed specifically for evaluating expressions that contain *no variables* (e.g., expressions that have already been fully assigned or only contain constants like `T` and `F`).

**Exception Handling:**
If either `evaluate(assignment)` or `evaluate()` attempts to evaluate a `Var` that has no assigned value in the map, your code cannot simply crash with a `NullPointerException`.

1. You must create a custom checked exception called `MissingVariableException`.
2. You must `throw` this exception whenever an unassigned variable is encountered during evaluation.
3. Because it is a checked exception, any code calling `evaluate()` must explicitly handle it. In your test classes or main execution blocks, you must use a `try-catch` block to catch the exception and gracefully print an error message, rather than allowing the program execution to halt unexpectedly.

## Part 3: String Representations

You must strictly adhere to these string representations for the automatic tester:

* Truth values: `T` or `F`
* Variables: their string name (e.g., `x`)
* Binary expressions require spaces and enclosing parentheses:
* `And(x, y)` -> `(x & y)`
* `Or(x, y)` -> `(x | y)`
* `Xor(x, y)` -> `(x ^ y)`
* `Nand(x, y)` -> `(x A y)`
* `Nor(x, y)` -> `(x V y)`
* `Xnor(x, y)` -> `(x # y)`


* Unary expressions require parentheses but no spaces: `Not(x)` -> `~(x)`

## Part 4: Universal Gates (Nandify & Norify)

In logic design, NAND and NOR are "universal gates," meaning any logical expression can be built using *only* NAND gates or *only* NOR gates.

* `nandify()` must return a new, equivalent `Expression` tree consisting exclusively of `Nand`, `Var`, and `Val` objects.
* `norify()` must return a new, equivalent `Expression` tree consisting exclusively of `Nor`, `Var`, and `Val` objects.

## Part 5: Logical Simplification

Expressions can often be shortened. The `simplify()` method must return a new, mathematically simplified `Expression`.

Because you cannot use `instanceof` or downcasting, you must design your simplification rules using polymorphism (e.g., an `And` object asking its left and right children what kind of simplifications they can offer).

Simplification is **recursive**: each expression must first simplify its children and then apply the local rule (if any) to the simplified children. As a consequence, simplification rules below should be read as applying to the *recursively simplified* sub-expressions, and each rule applies in either direction (e.g., `X & 1 -> X` covers both `X & 1` and `1 & X`).

Implement the following simplification rules (where `X` represents *any* sub-expression, not just a variable, `1` represents `Val(true)`, and `0` represents `Val(false)`):

* **AND (`&`)**
  * `X & 1 -> X`
  * `X & 0 -> 0`
  * `X & X -> X`


* **OR (`|`)**
  * `X | 1 -> 1`
  * `X | 0 -> X`
  * `X | X -> X`


* **XOR (`^`)**
  * `X ^ 1 -> ~(X)`
  * `X ^ 0 -> X`
  * `X ^ X -> 0`


* **NAND (`A`)**
  * `X A 1 -> ~(X)`
  * `X A 0 -> 1`
  * `X A X -> ~(X)`


* **NOR (`V`)**
  * `X V 1 -> 0`
  * `X V 0 -> ~(X)`
  * `X V X -> ~(X)`


* **XNOR (`#`)**
  * `X # 1 -> X`
  * `X # 0 -> ~(X)`
  * `X # X -> 1`



**Evaluating Identity (X vs X):**
When applying rules like `X & X -> X`, how do you know if the left sub-expression is identical to the right sub-expression?
Two expressions are considered identical if their **truth tables** match exactly. This means they must contain the exact same set of variables, and when evaluated against all possible true/false assignments of those variables, they yield the exact same results.

**The Tie-Breaker Rule:**
When a simplification rule involves two logically equivalent sub-expressions (e.g., `X & X -> X`), you must choose the one with the **shorter string representation** (i.e., the one where `toString().length()` is smaller). For example, if the left side simplifies to `(a | b)` and the right side simplifies to `((a | b) & T)`, both are logically equivalent, but the left side has a shorter string — so it should be kept.

**Deep Simplification Rule:**
An expression containing NO variables must be completely evaluated to its final truth value.
Example: `((T & T) | F) ^ T` -> `F`.

## What to Submit

Submit all created `.java` files, including your custom `MissingVariableException`. A `Main` class with an empty `main` method is sufficient — your implementation will be graded by an automated test suite that exercises `evaluate`, `nandify`, `norify`, and `simplify` on a variety of expressions and verifies **behavioral equivalence** (matching truth tables across all variable assignments), not specific stdout output. The only string-level contracts that are graded are the `toString()` formats locked in Part 3.