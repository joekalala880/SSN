# SSN Validator

This was Project 1 in a Java class I took in fall 2022. It's a small window where you type a Social Security Number, click "Validate SSN", and the program tells you if the number is in a valid format. "Reset" clears both boxes.

We were given a starter file (`SSNACM.java`) with an empty `init()` and an empty `actionPerformed()`, plus instructions for adding the ACM library to NetBeans. I wrote everything inside those two methods.

## Running it

The window is built with the ACM Java library (`GraphicsProgram` and `GLabel`) together with Swing's `JTextField` and `JButton`, so you need `acm.jar`. In NetBeans, right-click Libraries > Add JAR/Folder, choose `acm.jar`, and run `ssn.SSN`. From the command line:

```
javac -cp acm.jar -d out src/ssn/SSN.java
java -cp acm.jar:out ssn.SSN
```

## How it checks a number

When you click "Validate SSN", `actionPerformed()` first counts how many characters are digits with `Character.isDigit()`. Then it goes through a chain of `if / else if` checks and stops at the first one that fails:

1. the box is empty → "error no input"
2. the length isn't 11 (`###-##-####`) → "Wrong length"
3. it starts with 9 → "invalid"
4. the first group is `666` → "invalid"
5. the last group is `0000` → "invalid"
6. the first group is `000` → "invalid"
7. the middle group is `00` → "ivalid"
8. the dashes aren't at positions 3 and 6 → "ivalid"
9. there aren't exactly 9 digits → "invalid format"

If it gets through all of them, the result box says "valid". The groups are found with `substring()`, `indexOf("-")` and `lastIndexOf("-")`.

I have three versions from September 22, 23 and 24, 2022. Between the first and the second, I added the check for an empty box and comments on each check. The last version is mostly formatting. This repo has that code (the class was renamed from `SSN1` to `SSN` when I moved it into a new project in 2025).

## Testing it again

To try a lot of inputs without clicking, I copied the checks into a small test class and ran them in 2026. These are the real results:

```
"123-45-6789"  -> valid
""             -> error no input
"123456789"    -> Wrong length
"923-45-6789"  -> invalid
"666-45-6789"  -> invalid
"000-45-6789"  -> invalid
"123-00-6789"  -> ivalid
"123-45-0000"  -> valid
"12-345-6789"  -> ivalid
"abc-de-fghi"  -> invalid format
"123456789ab"  -> crashes (StringIndexOutOfBoundsException)
```

Three problems showed up:

- `123-45-0000` is accepted. The check takes the text starting at the last dash, so it compares `-0000` with `0000`, and they never match. It should start one character after the dash.
- Eleven characters with no dashes crash the program. `indexOf("-")` returns -1, and `substring(0, -1)` throws an exception. The dash position check should come before the checks that use `indexOf()`.
- Two messages are misspelled ("ivalid"), and the second length check near the end ("missing work") can never run, because the length was already checked at the start.

The same program is also in my [Social-Security-Number](https://github.com/joekalala880/Social-Security-Number) repo, which has the original `SSN1` version.
