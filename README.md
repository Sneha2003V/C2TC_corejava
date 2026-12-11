# Core Java practice programs

Small Java programs written while learning core Java: object-oriented programming, exceptions, collections, threads and a JDBC (MySQL) console app. Each program is short and shows one idea, and most have their own `main` method so you can run them one by one.

## What is inside

All `.java` files sit in the top folder, but they belong to three Java packages.

### 1. Object-oriented programming (`org.tnsif.java`)

| Topic | Files |
|---|---|
| Access modifiers (private, protected, default, public) | `Base.java`, `ExecutorOne.java`, `ExecutorTwo.java` |
| Abstract classes | `Shape.java`, `Square.java`, `Rectangle.java`, `AbstractMain.java` |
| Abstract class chain + interface | `Food.java` (interface), `Sweet.java`, `Halwa.java`, `CarrotHalwa.java` |
| Single and hierarchical inheritance | `Citizen.java`, `Student.java`, `Mp.java`, `SingleInheritenceMain.java`, `HierarchialInheritence.java` |
| Method overriding | `RBI.java`, `SBI.java`, `ICICI.java` (different interest rates), `MethodOverridingMain.java` |
| The `final` keyword | `FinalMain.java`, `FinalMethod.java`, `FinalMethodTest.java`, `FinalVariable.java` |

### 2. Java basics, exceptions, collections and threads (`com.tnsif`)

| Topic | Files |
|---|---|
| Arrays and `Arrays` helper methods (sort, binary search, compare) | `ArrayDemo.java`, `MDArray.java`, `MDArrayExample.java`, `StudentArray.java`, `Student1.java` |
| Static variables, static blocks, constructors | `MyClass.java`, `MyClassMain.java`, `EmployeeStatic.java` |
| Exceptions: custom exception, multi-catch, divide by zero | `InvalidAgeException.java`, `AgeTestDemo.java`, `MulticatchDemo.java`, `Demo.java` |
| Collections: List, ArrayList, LinkedList, Vector, HashSet, ArrayDeque | `ListDemo.java`, `ArrayListDemo.java`, `LinkedListDemo.java`, `VectorDemo.java`, `HashSetDemo.java`, `ArrayDequeDemo.java` |
| Threads: extending `Thread` and implementing `Runnable` | `ChildThread.java`, `ChildThreadMain.java`, `ChildThreadTwo.java`, `ChildThreadTwoMain.java` |

### 3. JDBC employee app (`com.jdbc.model`)

A menu-driven console app that stores employees in a MySQL table. It can insert, list all, find by ID, delete and update employees.

| File | What it does |
|---|---|
| `EmployeeMain.java` | The menu (1 insert, 2 select all, 3 select by ID, 4 delete, 5 update, 6 exit). |
| `DatabaseService.java` | Runs each database action (`PreparedStatement` or `Statement`), closing connections with try-with-resources. |
| `DatabaseUtil.java` | Loads the MySQL driver and opens the connection. |
| `QueryUtil.java` | The SQL queries. |
| `Employee.java` | The employee class (ID, name, address, salary). |

## How to run

You need Java 17 or newer (JDK).

Compile everything into an `out` folder (two files are left out, see "Known issues"):

```bash
javac -d out $(ls *.java | grep -v -e ArrayListDemo.java -e StudentArray.java)
```

Run one program by its full name (package + class):

```bash
java -cp out com.tnsif.ArrayDemo
java -cp out org.tnsif.java.AbstractMain
java -cp out org.tnsif.java.MethodOverridingMain
```

The JDBC app also needs a running MySQL server with a database called `b87` and an `employee` table (`employee_id`, `employee_name`, `employee_address`, `employee_salary`), plus the MySQL Connector/J jar:

```bash
java -cp "out:mysql-connector-j.jar" com.jdbc.model.EmployeeMain
```

## Checks

- `.github/workflows/ci.yml`: compiles every Java file on each push.
- `.github/workflows/security.yml`: secret scan (gitleaks).
- `PRODUCTION_CHECKLIST.md`: what is done and what is still open.

## Known issues (good practice fixes)

- `ArrayListDemo.java` does not compile: it adds an `int`, a `String` and a `double` to a `List<Long>`.
- `StudentArray.java` does not compile: it uses `Student` from another package without importing it.
- `DatabaseUtil.java` has the database user and password written in the code. Reading them from environment variables (`System.getenv`) is safer.
- The files would normally sit in folders that match their packages (for example `src/com/tnsif/`), with Maven or Gradle and JUnit tests.
