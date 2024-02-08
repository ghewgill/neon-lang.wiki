This proposal describes a change to expression parsing rules to support better understanding.

# Operator Precedence

The arithmetic operator precedence currently follows the usual ordering:

* `^` - exponentiation - highest precedence
* `*` `/` `MOD` - multiplication and division
* `*` `-` - addition and subtraction - lowest precedence

This means that the expression `4 + 5 * 6` will be understood as `4 + (5 * 6)` and evaluate to 34.

# Proposal

The proposed change is that arithmetic expressions will be disallowed if the insertion of any parentheses anywhere in the expression would change the meaning of the expression. So for example the expression `4 + 5 * 6` would be disallowed because insertion of parentheses around the addition, as `(4 + 5) * 6`, would change the meaning (in this example it would evaluate to 54, instead of 34).

The purpose of this is to eliminate misunderstandings of the meaning of expressions, if the reader is unfamiliar with the usual arithmetic precedence rules.

# Examples

* `4 + 5 + 6` - ok
* `4 + 5 - 6` - ok
* `4 + 5 * 6` - disallowed because `(4 + 5) * 6` means something different
* `4 + 5 / 6` - disallowed because `(4 + 5) / 6` means something different
* `4 - 5 + 6` - disallowed because `4 - (5 + 6)` means something different
* `4 - 5 - 6` - disallowed because `4 - (5 - 6)` means something different
* `4 - 5 * 6` - disallowed because `(4 - 5) * 6` means something different
* `4 - 5 / 6` - disallowed because `(4 - 5) / 6` means something different
* `4 * 5 + 6` - disallowed because `4 * (5 + 6)` means something different
* `4 * 5 - 6` - disallowed because `4 * (5 - 6)` means something different
* `4 * 5 * 6` - ok
* `4 * 5 / 6` - ok
* `4 / 5 + 6` - disallowed because `4 / (5 + 6)` means something different
* `4 / 5 - 6` - disallowed because `4 / (5 - 6)` means something different
* `4 / 5 * 6` - disallowed because `4 / (5 * 6)` means something different
* `4 / 5 / 6` - disallowed because `4 / (5 / 6)` means something different
