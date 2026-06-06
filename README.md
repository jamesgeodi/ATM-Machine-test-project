# ATM Machine

## A functional ATM project written in Java

This project simulates an automated teller machine (ATM) that stores the
user's bank account, account number, and password. With this ATM, users
are able to:

* Make deposits
* Withdraw money
* View their account balance

---
## Installation

### Dependencies

This project requires Java 8 or a later version to run.

### User Installation

To run the project:

1. Clone this repository to your local machine.
2. Make sure `ATM.java`, `Account.java`, and `OptionMenu.java` are stored in a single folder.
3. Use a Java IDE (e.g. Eclipse, IntelliJ, or NetBeans) to view these files.
4. You can also use the command prompt (Windows) or terminal (Mac/Linux) and `cd` into the project directory.
5. Run: `javac ATM.java`
6. After completion the folder will contain the compiled `.class` files.
7. Run: `java ATM`

---
## Utilities

A small shared helper lives in [Utils.java](./ATM/Utils.java).

```java
Utils.add(2, 3); // -> 5
```

---
# For Developers

## Contribution Guidelines

### Working on Issues

If you see an issue that has not been raised, create an issue first and discuss the changes you want to make.

### Writing Your First Pull Request

1. Fork this repository on GitHub.
2. Create a branch for the issue you want to work on.
3. When finished, push from your branch and open a pull request using the "Compare and pull request" button.
4. Make sure to reference the issue your pull request addresses.
