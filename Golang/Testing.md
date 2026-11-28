### Go Test File Naming Conventions

In Go, test files reside in the same directory and package as the code they test. They follow the naming convention:

```Plaintext
<filename>_test.go
```

Where `<filename>` corresponds to the source file being tested.

**Example Directory Structure:**

```Plaintext
auth/
├── auth.go
└── auth_test.go
```

The Go toolchain automatically identifies any file ending in `_test.go` as a test file, compiling it only during `go test` and excluding it from regular application builds (`go build`).

# Test Function Signature & Naming Conventions

In Go, any unit test function must follow a strict naming convention and signature for the `go test` runner to discover and execute it automatically.

#### Key Requirements

1. **Prefix:** The function name must begin with `Test`.
2. **Casing:** The character immediately following `Test` must be an uppercase letter.
3. **Signature:** It must accept a single parameter of type `*testing.T` and return no values.
Example

```go
func TestIsValid(t *testing.T) {

}
```

# Failing a Test

In Go, logging a failure without stopping the entire test function is done using `t.Error` or `t.Errorf`. These methods mark the test as **failed** and record an error message, but allow the remaining code inside the test function to continue running.
Example

```go
package main

import "testing"

func Test_isPrime(t *testing.T) {
 result, msg := isPrime(0)
 if result {
  t.Errorf("with %d as test parameter, got true but expected false", 0)
 }
 
 if msg != "0 is not prime by definition" {
 t.Error("wrong message returned", msg)
 }
}
```

# Running Tests

The Go toolchain provides the built-in `go test` command to compile test files, run matching test functions, and report results.

| Command                | Description                                                                      |
| ---------------------- | -------------------------------------------------------------------------------- |
| `go test .`            | Runs all tests in the current directory.                                         |
| `go test ./...`        | Recursively finds and runs tests across the current package and all subpackages. |
| `go test -v .`         | Runs tests in **verbose** mode.                                                  |
| `go test -run TestXxx` | Runs a specific test                                                             |

# Table-Driven Tests

Table-driven testing is the idiomatic Go pattern for writing clean, scalable, and maintainable unit tests. Instead of writing separate test functions for every single scenario, you define your test inputs and expected outputs inside a slice of structs (the "table") and iterate over them using a loop.

## Core Anatomy

A standard table-driven test consists of three main parts:

1. **The Test Case Struct:** Defines the shape of a single test scenario (inputs, expected outputs, error expectations, and a descriptive name).
2. **The Test Table (Slice):** A slice literal containing all individual test cases.
3. **The Execution Loop:** Iterates over the slice, typically running each case inside an isolated subtest (`t.Run`).

## `t.Run` (Subtests) vs. Plain `for` Loop

|**Feature**|**Using t.Run Subtests**|**Plain for Loop**|
|---|---|---|
|**Failure Isolation**|A failure (`t.Fatal`) stops **only that specific case**; subsequent tests still run.|`t.Fatal` aborts the **entire test function**; subsequent test cases are skipped.|
|**CLI Filtering**|Can filter and target individual cases via `-run` flags.|Cannot run individual cases without altering code.|
|**Parallelism**|Supports concurrent execution via `t.Parallel()`.|Sequential only.|
|**Scoped Cleanup**|`t.Cleanup()` runs immediately after each subtest finishes.|`t.Cleanup()` defers execution until the parent test completes.|
|**Verbose Output (`-v`)**|Distinct hierarchal status for each subtest (`=== RUN`, `--- PASS`).|A single test entry in logs; failures blend into one overall output block.|
plain for example:

```go
package main

import "testing"

func Test_isPrime(t *testing.T) {
 primeTests := []struct {
  name string
  testNum int
  expected bool
  msg string
 }{
  {"prime", 7, true, "7 is a prime number!"},
  {"not prime", 8, false, "8 is not a prime number because it is divisible by 2"},
 }
 
 
 for _, e := range primeTests {
  result, msg := isPrime(e.testNum)
  if e.expected && !result {
   t.Errorf("%s expected true but got false", e.name)
  }
  
  if !e.expected && result {
   t.Errorf("%s expected false but got true", e.name)
  }
  if e.msg != msg {
   t.Errorf("%s: expected %s but got %s", e.name, e.msg, msg)
  }
 }
 
}
```

# Test coverage

### 1. Basic Coverage Commands

| **Command**                            | **Description**                                                             |
| -------------------------------------- | --------------------------------------------------------------------------- |
| `go test -cover .`                     | Displays statement coverage percentage for the current directory.           |
| `go test -cover ./...`                 | Runs tests and prints coverage percentages across all packages recursively. |
| `go test -coverprofile=coverage.out .` | Runs tests and writes detailed execution statistics to an output file.      |
| `go tool cover -html=coverage.out`    | Show what code is covered and not covered in browser                        |

# Capturing `os.Stdout` in Go Tests

```go
// save a copy of os stdou
oldlOut := os.Stdout

// create a read and write pipe
r, w, _ := os.Pipe()

// set os.Stdout to our write pipe
os.Stdout = w
  
// call the funciton to test
theFunction()
 
// close our writer
_ = w.Close()

// reset os.Stdout to what it was before
os.Stdout = oldlOut

// read the output of our prompt function
out, _ := io.ReadAll(r)

// perform out test
```

# Test setup and teardown

Use `TestMain(m *testing.M)` to manage package-level setup before tests execute and teardown after they finish.

- **One per package:** You can define only one `TestMain` function per package. Declaring a second `TestMain` in another test file within the same package causes a compilation error.
- **Extract helper functions:** Place setup and teardown logic in separate functions rather than inline inside `TestMain`. This keeps the entry point readable and easier to maintain.
- **Always propagate the exit code:** Capture the integer returned by `m.Run()` and pass it to `os.Exit()`. Omitting `os.Exit()` causes the test binary to exit with status `0` by default, reporting false positives to your test runner or CI pipeline even when tests fail.
- **Call teardown before exiting:** `os.Exit()` terminates the process immediately and skips any `defer` statements, so run `teardown()` explicitly before calling `os.Exit()`.

```go
func TestMain(m *testing.M) {
 
 setup()

 e := m.Run()

 teardown()  

 os.Exit(e)
}
```

# Init functions

Use `init()` for setup-only logic that must run before tests execute when no teardown is required.

- **Not restricted to tests:** Unlike `TestMain`, `init()` is a standard Go feature available in both production code and test files.
- **Runs before `main`:** Go automatically executes `init()` functions before any `main` function—whether that is your application's `main()` or the Go test runner's entry point (including `TestMain`).
- **Multiple definitions allowed:** Unlike `TestMain`, you can define multiple `init()` functions within the same package (and even within the same file).
- **Fixed signature:** `init()` takes no parameters, returns no values, and cannot be called explicitly.

```go
func init() {
 // implementation
}
```

# Deferred Functions (`defer`)

Use `defer` to handle teardown logic scoped strictly to a single test function so cleanup does not leak outside the current test.

- **Not restricted to tests:** Like `init()`, `defer` is a standard Go feature used in both production code and test files.
- **Runs when the surrounding function exits:** A deferred function call executes only after its enclosing function finishes—whether it returns normally or exits due to a `panic`.
- **Flexible syntax:** You can defer a named helper function or an inline anonymous function (which must be invoked immediately with `()`).

```go
// Named function 
defer teardown() 
// Inline anonymous function 
defer func() { 
 // teardown logic 
}()
```

# benchmarks

`testing` package and the `go test -bench` command. Benchmark functions live in `*_test.go` files, start with `Benchmark`, and accept a `*testing.B` parameter.
