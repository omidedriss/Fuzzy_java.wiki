Welcome to the Fuzzy_java wiki!
**### Fuzzy Control**
Fuzzy Control means the open and closed-loop control of technical processes, including the
processing of measured values, which is based on the use of fuzzy rules and their processing with
the help of Fuzzy Logic.
The input information comprises real variables in the form of measurable process variables, derived
variables, as well as set points. The output variables are real variables in the form of correcting
variables. Transformations must be performed between the input and output variables of the process
and the Fuzzy world (fuzzification, defuzzification). The core component of Fuzzy Control consists of
the linguistic rules of the rule base and the inference.
Fuzzification
The determination of the matching of input variables with the linguistic terms is referred to as
fuzzification. To this end, the actual degree of membership for input variables is determined for each
linguistic term of the corresponding linguistic variable.
Rule base
The rule base contains empirical knowledge concerning the operation of a particular process under
consideration. Linguistic rules are used to represent the knowledge. It can be easily shown that a
fuzzy rule Rj based on an OR combination of m statements can be represented by m rules, whose
statements are only combined by AND
If two input variables and one output variable are available, and if these two input variables are
combined only by AND, the rule base can be given in the form of a matrix, where the values of the
input variables are assigned to the columns and/or lines, and the fields of the matrix contain the
values of the output variable