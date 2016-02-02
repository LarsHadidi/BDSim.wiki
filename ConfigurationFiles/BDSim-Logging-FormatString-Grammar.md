```
filter:
   condition { op condition }

op:
   &
   and
   |
   or

condition:
   !condition
   not condition
   (filter)
   %attribute_name%
   %attribute_name% relation operand

relation:
   >
   <
   =
   !=
   >=
   <=
   begins_with
   ends_with
   contains
   matches
```
