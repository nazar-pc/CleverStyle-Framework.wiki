For some cases system needs to catch setting of http headers. For this purpose there is special function `_header()`.

Syntax of `_header()` function is the same as for `header()`, you need to just replace one with another, otherwise headers might not be set in certain edge cases.
