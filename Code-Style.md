Based on the Microsoft style. The purpose of a code style is to:

* Create a consistent look to the code, so that readers can focus on content, not layout.
* Enable readers to understand the code more quickly by making assumptions based on previous experience.
* Facilitate copying, changing, and maintaining the code.

# Naming conventions

Based upon [Microsoft Naming Convention](https://msdn.microsoft.com/en-us/library/ms229045(v=vs.110).aspx), reproduced in brevity below.

## Word Choice

* ✓ DO choose easily readable identifier names.
 * For example, a property named HorizontalAlignment is more English-readable than AlignmentHorizontal.
* ✓ DO favor readability over brevity.
 * The property name CanScrollHorizontally is better than ScrollableX (an obscure reference to the X-axis).
* X DO NOT use underscores, hyphens, or any other nonalphanumeric characters.
* X DO NOT use [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation).
 * Hungarian notation means that _"the name of a variable or function indicates its type or intended use"_.
 * No _cb_ prefix in callback variables, no _s__ prefix on static fields, and so on.
 * The one exception is capital I in fron of interface names.

## Using Abbreviations and Acronyms

* X DO NOT use abbreviations or contractions as part of identifier names.
 * For example, use GetWindow rather than GetWin.
* X DO NOT use any acronyms that are not widely accepted, and even if they are, only when necessary.

## Avoiding Language-Specific Names

* ✓ DO use semantically interesting names rather than language-specific keywords for type names.
 * For example, GetLength is a better name than GetInt.
* ✓ DO use a generic CLR type name, rather than a language-specific name, in the rare cases when an identifier has no semantic meaning beyond its type.
* ✓ DO use a common name, such as value or item, rather than repeating the type name, in the rare cases when an identifier has no semantic meaning and the type of the parameter is not important.

# Coding conventions

Based upon [Microsoft Coding Conventions](https://msdn.microsoft.com/en-us/library/ff926074.aspx), reproduced in brevity below.

## Layout

* Write only one statement per line.
* Write only one declaration per line.
* If continuation lines are not indented automatically, indent them one tab stop (four spaces).
* Add at least one blank line between method definitions and property definitions.
* Use parentheses to make clauses in an expression apparent.

## Commenting Conventions

* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) and the comment text.
* Do not create formatted blocks of asterisks around comments.

## Language Guidelines

Shows best C# practices.

### Implicitly Typed Local Variables

* Implicitly typed variables, declared with the keyword `var`, should be avoid. Explicit typing is best typing. This is a deviation from the Microsoft style.

### Unsigned Data Type

* In general, use int rather than unsigned types. The use of int is common throughout C#, and it is easier to interact with other libraries when you use int.

### Exception Handling

* Use a try-catch statement for most exception handling.
* Simplify your code by using the using statement. If you have a try-finally statement in which the only code in the finally block is a call to the Dispose method, use a using statement instead.

### Event Handling

* If you are defining an event handler that you do not need to remove later, use a lambda expression.

### Static Members

* Call static members by using the class name: ClassName.StaticMember. This practice makes code more readable by making static access clear. Do not qualify a static member defined in a base class with the name of a derived class. While that code compiles, the code readability is misleading, and the code may break in the future if you add a static member with the same name to the derived class.

### LINQ queries

* Discussed in [#182](https://github.com/TeamPorcupine/ProjectPorcupine/issues/182), we might deviate here as well.

### Use concise style whenever possible

* For arrays.
* For delegates.
* For object initialization. 

