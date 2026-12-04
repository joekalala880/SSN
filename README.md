# SSN Validator

A small Java program with a window where you type a Social Security Number and click "Validate SSN". It checks the format `###-##-####` and a few rules (it can't start with 9, the first group can't be 666 or 000, the middle can't be 00, and there must be 9 digits). "Reset" clears the boxes.

The window uses the ACM graphics library (`GraphicsProgram`, `GLabel`) with Swing text fields and buttons, so you need `acm.jar` on the classpath. In NetBeans, add it under Libraries and run `ssn.SSN`.

Known issues: `123-45-0000` is accepted even though the last group can't be 0000 (the check compares `-0000` with `0000`), 11 characters with no dashes crashes it (`substring(0, -1)`), and a couple of messages say "ivalid".

The same program is also in [Social-Security-Number](https://github.com/joekalala880/Social-Security-Number).
