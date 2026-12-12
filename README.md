# Python_learning

I am organizing my Python learning notes in a cleaner, more structured way. Earlier, I misunderstood a few concepts, so I am reviewing them from scratch and writing clear notes I can revisit later.

## String Operations
Techniques and methods for manipulating strings and formatting text:
- `.lower()`, `.upper()`, `.title()`
- Indexing and slicing
- `.rjust()`, `.center()`
- f-strings: `f"text {variable_name} text"`
- Regex (`re`): `re.split()`, `re.findall()`, `re.search()`, `re.sub()`
- `.replace()`, `.find()`, `.count()`, `.startswith()`, `.endswith()`
- `.strip()`, `.removeprefix()`, `.removesuffix()`, `.split()`, `.join()`
- `.isdigit()`, `.isalpha()`

## Lists and Tuples
Ordered collections that can hold different data types. Lists use square brackets (`[...]`) and are mutable; tuples use parentheses (`(...)`) and are immutable.
- Lists can be modified using `.append()`, `.extend()`, `.insert()`, `.remove()`, `del`, and `.sort()`.
- Elements in lists and tuples can be accessed by index, including inside nested lists and tuples.

## Dictionaries
Key-value mappings written as `{'key': value}` with comma-separated pairs.
- Creating dictionaries, adding/updating keys and values, and reading values.
- Lookup uses an exact key (such as `d['key']` or `d[(0, 1)]` if `(0, 1)` is a stored key), not positional list indexing—missing keys raise a `KeyError`.

## Sets
Unordered collections of unique elements.
- Deduplicating items by converting a list with `set(...)`.
- Set operations: `.union()`, `.intersection()`, `.difference()`, `.issubset()`, and `.issuperset()`.

## Condition and Branching
Using comparison operators, logical operators, and `if` / `elif` / `else` blocks to run code based on conditions.

## Loops
Used to repeat blocks of code:
- `for` loops work well when iterating over a sequence or a known number of steps.
- `while` loops work well when repetition depends on a condition changing or stopping.
- `continue` skips the rest of the current iteration, while `break` exits the loop early.
