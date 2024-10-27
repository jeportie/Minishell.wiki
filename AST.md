## 1. **What is an AST?**

An **Abstract Syntax Tree (AST)** is a tree representation of the structure of a program's source code. Each node of the tree corresponds to a construct occurring in the source code. In the context of a shell, the AST is used to represent user commands, operators (pipes, redirections), and control structures (like logical operators `&&`, `||`).

**Why develop an AST?**
- **Efficiency**: The AST simplifies execution by transforming input into a hierarchical structure that can be traversed for command execution.
- **Modularity**: Each node can represent a different type of operation, allowing clean separation of logic.
- **Extendability**: An AST is flexible, making it easier to add new features like logical operators or custom commands in the future.
- **Error Handling**: Parsing errors can be identified early in the process.

---

## 2. **AST Structure in Minishell**

The AST for your Minishell needs to represent user commands and their relations (pipes, logical operators, redirections). Here’s how we’ll structure it:

- **Command Node**: Represents a command like `ls`, `echo`, etc.
- **Pipe Node**: Represents a pipe (`|`), connecting two commands.
- **Redirection Node**: Represents input/output redirections (`>`, `<`, `>>`, `<<`).
- **Logical Node**: Represents logical operators (`&&`, `||`), used for conditional command execution.
  
### Example:

Let’s take an example command:

```bash
cat file.txt | grep "pattern" && echo "Found"
```

The corresponding AST would look like this:

```
        &&
       /  \
      |    echo
     / \
  cat  grep
```

- **`cat file.txt`** and **`grep "pattern"`** are connected by a **Pipe Node**.
- The output of the **Pipe Node** is connected to the logical **&&** operator.
- The **echo** command is executed only if the pipeline on the left succeeds.

---

## 3. **Subshells vs Classic AST**

### **Classic AST**:
- **AST** is a straightforward hierarchical structure of commands and operators.
- It allows structured, sequential execution of commands.
- Easier to extend and manage as all nodes (commands, operators) are clearly defined and interconnected.

### **Subshells**:
- A subshell is a child process that runs its own shell, allowing isolated command execution. Subshells are commonly used for grouping commands (`(cmd1; cmd2)`), backgrounding processes (`cmd &`), or handling redirections.
- **Subshells** can introduce complications, especially for variable handling, as variables set in a subshell don’t affect the parent shell.
- Using subshells can simplify some parsing cases, such as when grouping commands with parentheses, but it adds overhead and complexity to the AST and execution model.

### **Parsing Strategy Decision**:
- **Classic AST** will be our primary approach. It’s efficient and will handle most of the shell’s requirements.
- **Subshells** will be implemented only when necessary, such as when handling command grouping (e.g., `(cmd1; cmd2)`).
- This keeps the codebase cleaner, prevents unnecessary process creation, and simplifies variable management.

---

## 4. **Common Bugs, Exceptions, and Corner Cases**

Several well-known issues arise when implementing a shell with an AST:

1. **Command Grouping**:
   - Command sequences grouped with parentheses (e.g., `(cmd1; cmd2)`) are executed in a subshell. We need to account for grouping in the AST.

   **Example**:
   ```bash
   (echo "Hello"; echo "World")
   ```
   Here, both commands are executed in a subshell, meaning any environment changes don’t affect the parent shell.

2. **Error Handling with Redirections**:
   - Redirections often produce tricky bugs when improperly handled.
   - Example: `echo hello > file > anotherfile`. The shell should raise an error as multiple output redirections are invalid.

3. **Multiple Logical Operators**:
   - Handling mixed logical operators (`&&` and `||`) in one command needs careful precedence rules.
   
   **Example**:
   ```bash
   cmd1 && cmd2 || cmd3
   ```
   The AST should ensure `cmd2` is only executed if `cmd1` succeeds, but `cmd3` is executed if `cmd2` fails.

4. **Here-documents (`<<`)**:
   - `<<` requires special handling to capture multiline input until a delimiter is reached. This is an edge case that can introduce bugs if not parsed correctly.

5. **Wildcards (`*`)**:
   - Implementing wildcard expansion involves additional processing before the AST is built, requiring integration with directory reading functions (`opendir`, `readdir`).

6. **Background Processes**:
   - Commands executed with `&` run in the background. We’ll need to handle this by forking properly and not waiting for the background process to complete.

---

## 5. **Real-World Use of ASTs**

ASTs are used extensively in programming languages, compilers, and shells for their flexibility and structured representation of complex syntaxes.

- **Compilers**: Languages like C, Python, and Java use ASTs to represent source code. After parsing the code into an AST, the compiler can analyze and generate machine code.
- **Bash and Zsh**: Both use ASTs internally to manage command execution, redirections, and pipes efficiently.
- **Programming Editors**: ASTs are used in editors for syntax highlighting, autocompletion, and error detection.

---

## 6. **Why Develop an AST for a Shell?**

Developing an AST is crucial for:

- **Managing Complexity**: Shell commands often have complex syntax, including nested operations, pipes, and logical operators. The AST simplifies managing this complexity.
- **Execution Optimization**: ASTs allow for optimization during execution. For example, short-circuit evaluation for logical operators (`&&`, `||`) can be easily implemented with an AST.
- **Extendability**: An AST can be extended to support new shell features, like additional logical operators or command grouping, without significant code restructuring.

---

## Schematics and Diagrams

Here’s a visual representation of a few example ASTs:

---

### 1. **Simple Command**

**Command Line:**

```bash
ls
```

**AST Diagram:**

```
[COMMAND]
   |
 "ls"
```

**AST Strategy:**

- **Node Type**: `COMMAND` node.
- **Structure**: Since there are no arguments or operators, the AST consists of a single node representing the `ls` command.
- **Parsing Strategy**: Create a `COMMAND` node with the command name `ls`.
- **Execution Strategy**: Execute the `ls` command directly.

---

### 2. **Command with Arguments**

**Command Line:**

```bash
echo "Hello, World!"
```

**AST Diagram:**

```
[COMMAND]
   |
 "echo"
   |
"Hello, World!"
```

**AST Strategy:**

- **Node Type**: `COMMAND` node with arguments.
- **Structure**: The `COMMAND` node contains the command `echo` and its argument `"Hello, World!"`.
- **Parsing Strategy**: Tokenize the input to identify the command and its arguments, then create a `COMMAND` node with this information.
- **Execution Strategy**: Pass the arguments to the `echo` command during execution.

---

### 3. **Command with Input Redirection**

**Command Line:**

```bash
sort < unsorted.txt
```

**AST Diagram:**

```
 [REDIRECT_IN]
      /      \
[COMMAND]   "unsorted.txt"
    |
  "sort"
```

**AST Strategy:**

- **Node Types**: `REDIRECT_IN` node with a `COMMAND` child and a filename.
- **Structure**: The `REDIRECT_IN` node indicates input redirection, where `sort` reads from `unsorted.txt`.
- **Parsing Strategy**: Identify the `<` operator, create a `REDIRECT_IN` node, and link the `COMMAND` node and the filename.
- **Execution Strategy**: Before executing `sort`, redirect its standard input to read from `unsorted.txt`.

---

### 4. **Command with Output Redirection**

**Command Line:**

```bash
ls > files.txt
```

**AST Diagram:**

```
 [REDIRECT_OUT]
      /      \
[COMMAND]  "files.txt"
    |
  "ls"
```

**AST Strategy:**

- **Node Types**: `REDIRECT_OUT` node with a `COMMAND` child and a filename.
- **Structure**: The `REDIRECT_OUT` node represents output redirection to `files.txt`.
- **Parsing Strategy**: Detect the `>` operator, create a `REDIRECT_OUT` node, and associate it with the `COMMAND` node and the target file.
- **Execution Strategy**: Redirect the standard output of `ls` to write to `files.txt`.

---

### 5. **Command with Append Output Redirection**

**Command Line:**

```bash
echo "New Entry" >> log.txt
```

**AST Diagram:**

```
 [APPEND_OUT]
      /      \
[COMMAND]  "log.txt"
    |
 "echo"
    |
"New Entry"
```

**AST Strategy:**

- **Node Types**: `APPEND_OUT` node with a `COMMAND` child and a filename.
- **Structure**: The `APPEND_OUT` node indicates that the output should be appended to `log.txt`.
- **Parsing Strategy**: Recognize the `>>` operator, build an `APPEND_OUT` node, and link it with the command and the file.
- **Execution Strategy**: Execute `echo "New Entry"` and append the output to `log.txt`.

---

### 6. **Command with Pipe**

**Command Line:**

```bash
ls | grep "test"
```

**AST Diagram:**

```
     [PIPE]
     /    \
[COMMAND][COMMAND]
   |        |
 "ls"    "grep"
           |
        "test"
```

**AST Strategy:**

- **Node Type**: `PIPE` node connecting two `COMMAND` nodes.
- **Structure**: Left child is the `ls` command; right child is `grep "test"`.
- **Parsing Strategy**: Identify the `|` operator, create a `PIPE` node, and attach the two commands as its children.
- **Execution Strategy**: Execute `ls`, pipe its output to `grep "test"`.

---

### 7. **Command with Multiple Pipes**

**Command Line:**

```bash
cat file.txt | grep "error" | sort
```

**AST Diagram:**

```
         [PIPE]
        /     \
   [PIPE]    [COMMAND]
   /   \          |
[COMMAND][COMMAND]"sort"
   |       |
 "cat"   "grep"
   |       |
"file.txt""error"
```

**AST Strategy:**

- **Node Types**: Nested `PIPE` nodes.
- **Structure**: The first `PIPE` node connects `cat file.txt` and `grep "error"`; the second `PIPE` node connects this result to `sort`.
- **Parsing Strategy**: Parse from left to right, building `PIPE` nodes as you encounter `|`, nesting them appropriately.
- **Execution Strategy**: Set up a pipeline where the output flows from `cat` to `grep`, then to `sort`.

---

### 8. **Command with Input and Output Redirection**

**Command Line:**

```bash
grep "search" < input.txt > output.txt
```

**AST Diagram:**

```
     [REDIRECT_OUT]
        /        \
 [REDIRECT_IN] "output.txt"
    /      \
[COMMAND] "input.txt"
    |
  "grep"
    |
 "search"
```

**AST Strategy:**

- **Node Types**: `REDIRECT_OUT` node with a `REDIRECT_IN` child.
- **Structure**: Input redirection is applied first, then output redirection.
- **Parsing Strategy**: Build the `REDIRECT_IN` node when `<` is found, then the `REDIRECT_OUT` node upon encountering `>`, nesting them accordingly.
- **Execution Strategy**: Redirect standard input from `input.txt`, then standard output to `output.txt`, before executing `grep "search"`.

---

### 9. **Command with Here-Document**

**Command Line:**

```bash
cat << EOF
Hello World
EOF
```

**AST Diagram:**

```
   [HEREDOC]
    /     \
[COMMAND] "EOF"
    |
  "cat"
```

**AST Strategy:**

- **Node Type**: `HEREDOC` node with a `COMMAND` child and a delimiter.
- **Structure**: The `HEREDOC` node holds the content provided until the `EOF` delimiter.
- **Parsing Strategy**: Recognize `<<`, create a `HEREDOC` node, read input until `EOF`, and associate it with the command.
- **Execution Strategy**: Provide the here-document content as standard input to `cat`.

---

### 10. **Command with Logical AND**

**Command Line:**

```bash
make && make clean
```

**AST Diagram:**

```
      [AND]
     /     \
[COMMAND][COMMAND]
   |         |
 "make"   "make"
            |
          "clean"
```

**AST Strategy:**

- **Node Type**: `AND` node connecting two `COMMAND` nodes.
- **Structure**: The left child is `make`, the right child is `make clean`.
- **Parsing Strategy**: Upon encountering `&&`, create an `AND` node and link the preceding and following commands.
- **Execution Strategy**: Execute `make`; if it succeeds, execute `make clean`.

---

### 11. **Command with Logical OR**

**Command Line:**

```bash
git commit || echo "Commit failed"
```

**AST Diagram:**

```
      [OR]
     /    \
[COMMAND][COMMAND]
   |        |
 "git"   "echo"
   |        |
"commit""Commit failed"
```

**AST Strategy:**

- **Node Type**: `OR` node connecting two `COMMAND` nodes.
- **Structure**: Left child is `git commit`, right child is `echo "Commit failed"`.
- **Parsing Strategy**: Identify `||`, create an `OR` node, and attach the commands.
- **Execution Strategy**: Execute `git commit`; if it fails, execute `echo "Commit failed"`.

---

### 12. **Command with Combined Logical Operators**

**Command Line:**

```bash
make && make test || echo "Tests failed"
```

**AST Diagram:**

```
          [OR]
         /    \
      [AND] [COMMAND]
     /     \     |
[COMMAND][COMMAND]"echo"
   |         |    |
"make"     "make" "Tests failed"
             |
           "test"
```

**AST Strategy:**

- **Node Types**: `AND` node connected to an `OR` node.
- **Structure**: `make && make test` forms the `AND` node; the result connects to `echo` via the `OR` node.
- **Parsing Strategy**: Parse `&&` and `||`, respecting operator precedence (usually left to right for same precedence).
- **Execution Strategy**: Execute `make`; if it succeeds, execute `make test`; if either fails, execute `echo "Tests failed"`.

---

### 13. **Command with Background Execution** *(Note: Bonus Feature)*

**Command Line:**

```bash
sleep 60 &
```

**AST Diagram:**

```
[BACKGROUND]
     |
 [COMMAND]
     |
  "sleep"
     |
   "60"
```

**AST Strategy:**

- **Node Type**: `BACKGROUND` node with a `COMMAND` child.
- **Structure**: The `BACKGROUND` node indicates the command should run in the background.
- **Parsing Strategy**: Recognize `&` at the end, create a `BACKGROUND` node, and attach the command.
- **Execution Strategy**: Execute `sleep 60` in a child process without waiting for it to complete.

---

### 14. **Command with Multiple Background Commands**

**Command Line:**

```bash
cmd1 & cmd2 &
```

**AST Diagram:**

```
[BACKGROUND]
     |
 [COMMAND]
     |
  "cmd1"

[BACKGROUND]
     |
 [COMMAND]
     |
  "cmd2"
```

**AST Strategy:**

- **Node Types**: Separate `BACKGROUND` nodes for each command.
- **Structure**: Each command followed by `&` creates its own `BACKGROUND` node.
- **Parsing Strategy**: Parse each command individually, creating a `BACKGROUND` node when `&` is encountered.
- **Execution Strategy**: Execute `cmd1` and `cmd2` concurrently in the background.

---

### 15. **Command with Subshell Execution**

**Command Line:**

```bash
(echo "Start"; ls)
```

**AST Diagram:**

```
 [SUBSHELL]
     |
 [SEQUENCE]
    /     \
[COMMAND][COMMAND]
   |         |
 "echo"     "ls"
    |
 "Start"
```

**AST Strategy:**

- **Node Type**: `SUBSHELL` node containing a `SEQUENCE` of commands.
- **Structure**: Commands inside parentheses are grouped under a `SUBSHELL` node.
- **Parsing Strategy**: Upon encountering `(`, create a `SUBSHELL` node and parse enclosed commands as a sequence.
- **Execution Strategy**: Execute the commands in a new subshell, so any environment changes do not affect the parent shell.

---

### 16. **Command with Pipe and Redirection**

**Command Line:**

```bash
ps aux | grep "python" > processes.txt
```

**AST Diagram:**

```
      [REDIRECT_OUT]
         /        \
      [PIPE]   "processes.txt"
      /    \
[COMMAND][COMMAND]
   |        |
 "ps"    "grep"
   |        |
 "aux"   "python"
```

**AST Strategy:**

- **Node Types**: `PIPE` node connected to a `REDIRECT_OUT` node.
- **Structure**: The pipeline output is redirected to `processes.txt`.
- **Parsing Strategy**: Build the `PIPE` node first, then upon encountering `>`, create a `REDIRECT_OUT` node.
- **Execution Strategy**: Execute `ps aux`, pipe to `grep "python"`, and redirect the final output to `processes.txt`.

---

### 17. **Command with Wildcard Expansion**

**Command Line:**

```bash
ls *.c
```

**AST Diagram:**

```
[COMMAND]
   |
 "ls"
   |
 "*.c"
```

**AST Strategy:**

- **Node Type**: `COMMAND` node with wildcard arguments.
- **Structure**: The argument `*.c` is subject to wildcard expansion.
- **Parsing Strategy**: Before building the AST, perform wildcard expansion to replace `*.c` with matching filenames.
- **Execution Strategy**: Execute `ls` with the list of `.c` files obtained from the expansion.

---

### 18. **Command with Multiple Redirections**

**Command Line:**

```bash
grep "error" < input.txt >> output.log
```

**AST Diagram:**

```
      [APPEND_OUT]
         /      \
  [REDIRECT_IN]"output.log"
     /      \
[COMMAND] "input.txt"
    |
  "grep"
    |
 "error"
```

**AST Strategy:**

- **Node Types**: `REDIRECT_IN` node inside an `APPEND_OUT` node.
- **Structure**: Input is redirected from `input.txt`, and output is appended to `output.log`.
- **Parsing Strategy**: Parse `<` and build `REDIRECT_IN`, then parse `>>` and wrap the existing node with `APPEND_OUT`.
- **Execution Strategy**: Set up both input and output redirections before executing `grep "error"`.

---

### 19. **Command with Logical AND and Pipes**

**Command Line:**

```bash
cmd1 | cmd2 && cmd3
```

**AST Diagram:**

```
      [AND]
     /     \
  [PIPE] [COMMAND]
   /   \      |
cmd1  cmd2  "cmd3"
```

**AST Strategy:**

- **Node Types**: `AND` node with a `PIPE` on the left and a `COMMAND` on the right.
- **Structure**: The pipeline is executed first; if it succeeds, `cmd3` is executed.
- **Parsing Strategy**: Parse the pipeline, then recognize `&&` and create an `AND` node linking the pipeline and `cmd3`.
- **Execution Strategy**: Execute the pipeline; if it returns success, execute `cmd3`.

---

### 20. **Command with Logical OR and Pipes**

**Command Line:**

```bash
cmd1 || cmd2 | cmd3
```

**AST Diagram:**

```
      [OR]
     /    \
[COMMAND][PIPE]
   |      /    \
 "cmd1"[COMMAND][COMMAND]
            |        |
          "cmd2"   "cmd3"
```

**AST Strategy:**

- **Node Types**: `OR` node connecting a `COMMAND` and a `PIPE`.
- **Structure**: If `cmd1` fails, the pipeline `cmd2 | cmd3` is executed.
- **Parsing Strategy**: Recognize `||`, create an `OR` node, and parse the right side as a pipeline.
- **Execution Strategy**: Execute `cmd1`; if it fails, execute the pipeline.

---