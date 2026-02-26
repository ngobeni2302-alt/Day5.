# Day5. Basic Syntax

## What are Tuples?

A tuple is an immutable, ordered collection of elements in Python. Tuples are similar to lists, but unlike lists, tuples cannot be modified after they are created. They are defined using parentheses `()` and elements are separated by commas. Tuples can contain elements of different data types and are commonly used to return multiple values from a function or protect data from accidental modification.

## Function Definitions

### `assign_variables()`
This function assigns values to five variables of different data types (an integer, a float, a string, and two booleans) and returns them as a tuple containing all five values: `(x, y, z, a, b)`.

### `get_variable_type(variable)`
This function takes a single variable as input and returns its data type as a string. It uses Python's `type()` function to determine the data type and converts it to a string representation.

### `get_variable_types()`
This function calls `assign_variables()` to get values, then uses `get_variable_type()` to determine the data type of each variable, and returns all five data types as a tuple: `(type_x, type_y, type_z, type_a, type_b)`.

### `arithmetic_operations()`
This function performs five arithmetic operations on the first two variables (x and y) obtained from `assign_variables()`: addition, subtraction, multiplication, division, and modulus. It returns all five results as a tuple: `(sum, difference, product, division, modulus)`.

### `get_numbers()`
This function generates a list containing numbers from 0 to 5 (inclusive) by iterating through a range and appending each number to an empty list, then returns the complete list.
