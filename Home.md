# Minishell Project

---

## 1. Introduction

Minishell is a 42 school project that involves building a simple Unix shell from scratch. The goal is to replicate core functionalities of bash or sh, providing users with an interactive prompt where they can execute commands, handle redirection, and manage pipes, signals, and environment variables. Additionally, we extend the project with unit tests and a strong development methodology based on extreme programming principles.

This wiki will serve as a comprehensive guide for the Minishell project, explaining our approach, environment, project structure, and development strategy.

---

## 2. Requirements

### Mandatory Features

The project requires implementing the following features:

- **Prompt display**: Show a prompt to receive user input.
- **Command history**: Maintain a history of commands that the user can navigate.
- **Command execution**: Run executables based on the `PATH` variable or specified absolute/relative paths.
- **Redirections**: Handle:
  - `>`: Output redirection.
  - `<`: Input redirection.
  - `>>`: Append output redirection.
  - `<<`: Here-document redirection.
- **Pipes**: Connect commands using `|` to pipe outputs between commands.
- **Built-in commands**:
  - `echo` with `-n`.
  - `cd` to change directories.
  - `pwd` to print the working directory.
  - `export` to set environment variables.
  - `unset` to unset environment variables.
  - `env` to list environment variables.
  - `exit` to close the shell.
- **Signal handling**:
  - `Ctrl-C`: Interrupt and show a new prompt.
  - `Ctrl-D`: Exit the shell.
  - `Ctrl-\`: Ignore.

### Bonus Features
- **Logical Operators**: Support `&&` and `||` for conditional execution of commands.
- **Wildcards**: Handle `*` to match files in the current directory.
### Allowed External Functions

In the Minishell project, we are allowed to use a wide range of external functions, categorized into specific groups for ease of reference:

1. **Readline Library Functions**:
   - `readline`: Reads a line of input with line editing capabilities.
   - `rl_clear_history`: Clears the command history.
   - `rl_on_new_line`: Updates the state of the input line after editing.
   - `rl_replace_line`: Replaces the current input line with a new string.
   - `rl_redisplay`: Refreshes the input line display after changes.
   - `add_history`: Adds the most recent command to the command history.

2. **Input/Output and Memory Functions**:
   - `printf`: Prints formatted output to the console.
   - `malloc`: Allocates memory dynamically.
   - `free`: Frees dynamically allocated memory.
   - `write`: Writes data to a file descriptor.
   - `read`: Reads data from a file descriptor.
   - `open`: Opens a file.
   - `close`: Closes a file descriptor.
   - `access`: Checks accessibility of a file.

3. **Process Management**:
   - `fork`: Creates a new process.
   - `wait`: Waits for a child process to change state.
   - `waitpid`, `wait3`, `wait4`: Waits for a process with additional options.
   - `execve`: Executes a program, replacing the current process image.
   - `kill`: Sends a signal to a process.
   - `exit`: Exits the current process with a status.

4. **Signal Handling**:
   - `signal`: Sets a signal handler for a given signal.
   - `sigaction`: Examines and changes the action taken by a signal.
   - `sigemptyset`, `sigaddset`: Initializes and manipulates signal sets.

5. **File Management and Status**:
   - `getcwd`: Gets the current working directory.
   - `chdir`: Changes the current working directory.
   - `stat`, `lstat`, `fstat`: Retrieves information about files.
   - `unlink`: Removes a file.
   - `opendir`, `readdir`, `closedir`: Handles directory reading.

6. **File Descriptors and Duplication**:
   - `dup`, `dup2`: Duplicates file descriptors.
   - `pipe`: Creates a pipe for inter-process communication.

7. **Error Handling**:
   - `strerror`: Returns a string describing the error number.
   - `perror`: Prints a description of the last error.

8. **Terminal and Device Control**:
   - `isatty`: Checks if a file descriptor refers to a terminal.
   - `ttyname`: Returns the name of the terminal associated with a file descriptor.
   - `ttyslot`: Returns the index of the current terminal.
   - `ioctl`: Controls the I/O settings of file descriptors.

9. **Environment Variables**:
   - `getenv`: Retrieves the value of an environment variable.

10. **Terminal Control Functions**:
    - `tcsetattr`, `tcgetattr`: Sets and gets terminal attributes.
    - `tgetent`, `tgetflag`, `tgetnum`, `tgetstr`: Handles terminal capability information.
    - `tgoto`: Moves the cursor to a specified position.
    - `tputs`: Sends control strings to the terminal.

---

## 3. Development Environment

### IDE Configuration

Our development environment revolves around Vim 9.1, a highly customizable text editor, which we have tailored with various plugins to support C development, testing, and debugging. This configuration enables fast, efficient, and flexible development with real-time feedback and streamlined Git integration.

Here’s the list of the tools and plugins we use:

1. **Vim 9.1 with server-client, clipboard, and Python3 support**: This version supports multi-file editing, server-client setups for debugging, and clipboard integration for copying and pasting text across applications.

2. **vim-rooter**: Automatically sets the working directory to the root of the project, ensuring that file paths remain consistent across different sessions.

3. **Nerd Tree**: A file explorer for navigating through project directories. It provides an overview of the project’s structure.

4. **Fzf Vim**: A fuzzy finder for quickly locating files, lines, or text within files. It's an essential tool for large codebases.

5. **vim tagbar**: A sidebar displaying tags (functions, variables, etc.) within the current file, improving navigation and understanding of large source files.

6. **Airline status bar**: Provides a sleek and informative status bar, showing file type, git branch, position in file, and other useful information.

7. **vim-fugitive**: Git wrapper for Vim. It allows seamless Git integration within Vim, making it easy to run Git commands directly from the editor.

8. **vim GV**: A Git log visualizer. It presents the commit history in a user-friendly way, allowing us to review commits and understand changes over time.

9. **vim-flog**: A visual interface for Git trees, helping us to understand branch structures and changes across multiple branches.

10. **vim ALE**: A linter that provides syntax checking and quickfix options for various languages, including C, which helps ensure code correctness.

11. **vim-buffet**: Enhanced buffer line management for efficiently handling multiple open files within the editor.

12. **YouCompleteMe (YCM)**: A code completion plugin that uses clangd as the compiler backend for C projects, providing real-time code suggestions and error checking.

13. **Vimspector**: A debugging plugin that supports stepping through code, inspecting variables, and managing breakpoints, with support for std lib debugging tools.

14. **Norminette plugin**: A plugin that checks 42 school’s coding norms directly inside Vim, ensuring compliance with school standards.

15. **Test Visualizer Plugin**: A custom plugin that integrates with Check tests compiled with CMake and CTest. It displays visual indicators (green/red) to show whether tests passed or failed, and provides a popup window with detailed test logs.

16. **Makefile Interface**: Prompts makefile commands, allowing management of the entire project within Vim. It also offers help sections and extra features for efficiency.

### IDE Benefits

- **Speed**: The plugins enhance our ability to navigate, edit, and compile code efficiently.
- **Portability**: We can use this setup on different machines and environments, ensuring a consistent experience.
- **Real-time Feedback**: With ALE and the test visualizer plugin, we receive immediate feedback on code correctness and test results.
- **Seamless Git Integration**: Plugins like vim-fugitive, vim-flog, and TIG enable smooth version control directly within the editor, improving team collaboration.

---

## 4. Project Structure

We follow a standardized project layout to ensure consistency and collaboration efficiency. The structure is designed to facilitate navigation, encourage modularity, and simplify testing.

### Directory Layout:

```
└── Project Root
    ├── include/
    │   ├── project.h               # Main project header linking all sub-headers
    │   ├── defines.h               # Optional: Define macros, constants
    ├── lib/
    │   ├── libfoo.a                # Example static library
    │   └── libbar.so               # Example shared library
    ├── assets/
    │   ├── logo.png                # Project logo or other images
    │   └── config.json             # Configuration files or templates
    ├── src/
    │   ├── sub_folder_name1/
    │   │   ├── function_name1.c    # Source file for function
    │   │   ├── module1.h           # Sub-folder header
    │   └── function_name2.c        # Another function
    ├── test_src/
    │   ├── CMakeLists.txt          # Managed by VisuTest for test integration
    │   ├── sub_folder_name1/
    │   │   └── test_function_name1.c  # Test file matching source
    │   ├── test_function_name2.c   # Another test file
    ├── ycm_extra_conf.py           # Configuration for YouCompleteMe plugin
    ├── .vimspector.json            # Configuration file for Vimspector plugin
    ├── Makefile                    # Build file
    └── .gitignore                  # List of files/folders to ignore in Git
```

### Key Rules:
- **Single Function per File**: Each `.c` file contains only one public function, with possible helper functions inside. This improves clarity, debugging, and modularity.
- **Multiple Header Files**: We allow multiple `.h` files across subfolders, but they must all be linked in the main `project.h` for simplicity and clarity in compilation.
- **Test Files**: For every `.c` file in `src/`, a corresponding test file is created in `test_src/`, prefixed with `test_`.

### Example: Directory Structure for Command Implementations
Let’s say you are implementing built-in commands such as `cd` and `echo`:

```
└── Project Root
    ├── src/
    │   ├── builtins/
    │   │   ├── cd.c                # cd command implementation
    │   │   ├── echo.c              # echo command implementation
    ├── test_src/
    │   ├── builtins/
    │   │   ├── test_cd.c           # Test for cd command
    │   │   ├── test_echo.c         # Test for echo command
```

Each function gets its own `.c` file and test, allowing clear and organized management of source code and tests.

---

## 5. Tools and Frameworks

### Check + CTest
- **Check Framework**: Used for writing unit tests to verify individual functions.
- **CTest**: Runs the tests in an organized manner and integrates with our Makefile for continuous testing.

**Example Test**:
To test the `cd` command implementation:

```c
void test_cd() {
    // Prepare arguments
    char *args[] = {"cd", "/home/user", NULL};
    // Execute the command
    int result = shell_execute(args);
    // Verify the result
    cr_assert_eq(result, 0); // Assuming success returns 0
    cr_assert_str_eq(getcwd(NULL, 0), "/home/user"); // Verify directory changed
}
```

### readline
- **readline Library**: Handles reading user input, allowing command line history and editing capabilities.
  
**Example**:
We use `add_history()` to store each command entered by the user:

```c
char *input = readline("minishell> ");
add_history(input);
```

### Personal Libraries

#### Libft
Our own utility library, `libft`, contains essential functions for memory management, string manipulation, and data structures. Here’s the header file:

```c
#ifndef LIBFT_H
# define LIBFT_H

// Standard includes
#include <unistd.h>
#include <stddef.h>
#include <stdlib.h>
#include <stdbool.h>

// Function prototype examples
int ft_atoi(const char *nptr);
char *ft_strdup(const char *s);
void ft_putchar_fd(char c, int fd);
void *ft_calloc(size_t nmemb, size_t size);
char **ft_split(char const *s, char c);
#endif /*LIBFT_H*/
```

#### libgc
The garbage collector we created to manage memory automatically. This library includes functions to allocate memory and clean it up at the end of the program.

**Key Functions**:
- `gc_malloc(size_t size)`: Allocates memory and registers it.
- `gc_collect(void)`: Cleans up all unlocked pointers to prevent memory leaks.

Here’s the header file for `libgc`:

```c
#ifndef LIBGC_H
# define LIBGC_H

typedef struct s_gc_node {
    void *ptr;
    struct s_gc_node *next;
} t_gc_node;

void *gc_malloc(size_t size);
void gc_collect(void);

#endif /*LIBGC_H*/
```

### Example Usage of libgc:
To allocate memory for a string safely:

```c
char *str = gc_malloc(50 * sizeof(char)); // Allocate 50 bytes
strcpy(str, "Hello, World!"); // Use allocated memory
```


---

## 6. Development Strategy

### Pair Programming Approach
We use extreme programming techniques to maximize collaboration and code quality:

- **Driver and Navigator Roles**: One person writes code (Driver) while the other reviews and suggests improvements (Navigator). After a set period, roles switch.
- **Continuous Feedback**: Regular check-ins and discussions about the code being written help ensure alignment and understanding.

### Git Workflow
Here’s a comprehensive breakdown of the branching strategy tailored to your Minishell project:

---

### 1. **Main Branch** (`main`)
The `main` branch is the protected, production-ready branch with stringent access and testing requirements. It’s reserved for stable code and is primarily accessible for final releases or important patches.

#### **Access and Restrictions**:
- **Terminal Access with Password**: Only accessible through a terminal with password-protected authentication.
- **File Push Policies**:
  - Documentation files (e.g., `README.md`, `CHANGELOG.md`, `.todo.md`) can be updated without restrictions, allowing easy maintenance of project documentation.
  - All code files and critical project resources must follow a strict workflow before merging.

#### **Workflow**:
1. **Linting**:
   - Runs the **Norminette linter** to ensure code adheres to 42 school’s standards.
2. **Testing**:
   - Executes the **Check** and **CTest** test suites on a Linux runner, ideally within your custom Docker container (`jeportie/vjej:latest`) to guarantee environment consistency.
3. **Review Process**:
   - Requires **peer review** by both team members, with checks on both code quality and test reliability before a merge.
4. **Merge Policy**:
   - **Only pull requests** from the `develop` branch are allowed. Direct commits to `main` are restricted to prevent accidental changes.

---

### 2. **Development Branch** (`develop`)
The `develop` branch is the primary branch for active development, holding the latest changes that are not yet considered stable enough for `main`. All new features, bug fixes, and experiments branch off from `develop` or a feature branch.

#### **Workflow**:
1. **Linting**:
   - Similar to `main`, it enforces Norminette linting to ensure coding standards are met.
2. **Testing**:
   - Runs all tests from the **feature branch** initiating the pull request and those in the `develop` branch to maintain cohesion and avoid regressions.
3. **Review Process**:
   - Requires **code and test review** to check compatibility and functionality before merging into `develop`.

#### **Merge Policy**:
   - Accepts pull requests from **feature branches** (`pair_*` or individual branches) after the changes have passed the linting and testing stages and received approval.
   - **Non-code files** (like `.md` files) are minimized in `develop` to avoid conflicts, especially in documentation changes and logs.

---

### 3. **Feature Branches**
Feature branches are used for adding new functionality or fixing specific issues, and are categorized based on the task and team involvement. They are created from `develop` and are named according to the following convention:

#### **Branch Types**:
- **Pair Branches**: Named with a prefix such as `pair_*`, these branches are shared between pairs of developers for joint tasks.
  - Example: `pair_cd_implementation` for implementing the `cd` command together.
- **Individual Branches**: Named based on the developer’s name or initials (e.g., `greg_init`), these branches allow team members to work independently on separate tasks.
  - Example: `greg_builtin_tests` for an individual working on tests for built-in commands.

#### **Workflow**:
1. **Development and Testing**:
   - Local development happens on the feature branch, using **Check** and **CTest** locally to verify the functionality and reliability of new code before opening a pull request.
2. **Pull Request**:
   - Once ready, the feature branch can open a pull request to `develop`.
   - It undergoes linting and testing against both `develop` and the feature branch’s new changes to ensure compatibility.

---

### 4. **Git Ignore Strategy**
To avoid merge conflicts from automatically generated files, particularly in `develop` and feature branches, a strategic `.gitignore` is applied:

- **Common Files**:
  - `build/`, `test_src/build/`, `CMakeCache.txt`, `CMakeFiles/`, and log files (`*.log`), along with object files (`*.o`, `*.so`, `*.a`), are ignored globally.
- **Automatic and Temporary Files**:
  - `.bak` directories, compile logs, and cache files are excluded to prevent conflicts and clutter during merges.

---

### **Workflow Summary**
- **Feature Branch** ⟶ **Develop**: Pull requests from feature branches go to `develop` with linting, testing, and peer review.
- **Develop** ⟶ **Main**: When `develop` reaches stability, a pull request to `main` follows stricter checks with mandatory Norminette, Check, and CTest validations plus a final code review.

This branching strategy provides a balance of stability for `main`, flexibility for active development in `develop`, and isolation for experimental features and individual tasks.

### Testing-Driven Development (TDD)
1. **Write the Test First**: Begin by writing a unit test for the desired functionality.
2. **Implement the Code**: Write the code to make the test pass.
3. **Refactor**: Clean up the code while ensuring all tests still pass.

## 5. Maintenance Manual

### Commands and Processes

#### 5.1. Working with Branches

- **Creating a New Feature Branch from `develop`:**

  ```bash
  git checkout develop
  git pull origin develop
  git checkout -b feature/my-new-feature
  ```

- **Pushing Changes to Feature Branch:**

  ```bash
  git add .
  git commit -m "Describe your changes"
  git push origin feature/my-new-feature
  ```

- **Creating a Pull Request:**

  - Go to GitHub and create a pull request from your feature branch to `develop`.

#### 5.2. Code Reviews

- **Reviewing a Pull Request:**

  - Both pair programmers should review the code.
  - Use GitHub's review tools to comment on code and approve changes.

#### 5.3. Running Tests Locally

- **Running Norminette:**

  ```bash
  norminette src/
  ```

- **Running Tests:**

  ```bash
  cd test_src
  cmake .
  make
  ctest --output-on-failure
  ```

#### 5.4. Dealing with Merge Conflicts

- **Pull Latest Changes Before Pushing:**

  ```bash
  git pull origin develop
  ```

- **Resolving Conflicts:**

  - Open conflicting files.
  - Look for conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
  - Choose the correct code and remove conflict markers.
  - Add and commit the resolved files.

#### 5.5. Maintaining Submodules

- **Initializing Submodules:**

  ```bash
  git submodule update --init --recursive
  ```

- **Updating Submodules:**

  ```bash
  git submodule update --remote --merge
  ```

#### 5.6. Updating the README To-Do List

- **Update `Minishell.todo.md`:**

  - Edit the `.Minishell.todo.md` file with new tasks or updates.

- **Run Update Script Locally (Optional):**

  ```bash
  python update_readme.py
  ```

- **Commit Changes:**

  ```bash
  git add .Minishell.todo.md README.md
  git commit -m "Update To-Do List"
  git push origin your-branch
  ```

---

### Example TDD Cycle
1. **Write a Test for echo**:
```c
void test_echo() {
    char *args[] = {"echo", "Hello World", NULL};
    int result = shell_execute(args);
    cr_assert_eq(result, 0); // Test should pass if the command executes successfully
}
```

2. **Implement the echo Command**:
```c
int shell_execute(char **args) {
    if (strcmp(args[0], "echo") == 0) {
        printf("%s\n", args[1]); // Print the argument
        return 0; // Success
    }
    return -1; // Unknown command
}
```

3. **Refactor and Run Tests**: Ensure all tests pass, then clean up the code if necessary.

---


### 1. **What is an AST?**

An **Abstract Syntax Tree (AST)** is a tree representation of the structure of a program's source code. Each node of the tree corresponds to a construct occurring in the source code. In the context of a shell, the AST is used to represent user commands, operators (pipes, redirections), and control structures (like logical operators `&&`, `||`).

**Why develop an AST?**
- **Efficiency**: The AST simplifies execution by transforming input into a hierarchical structure that can be traversed for command execution.
- **Modularity**: Each node can represent a different type of operation, allowing clean separation of logic.
- **Extendability**: An AST is flexible, making it easier to add new features like logical operators or custom commands in the future.
- **Error Handling**: Parsing errors can be identified early in the process.

---

### 2. **AST Structure in Minishell**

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

### 3. **Subshells vs Classic AST**

#### **Classic AST**:
- **AST** is a straightforward hierarchical structure of commands and operators.
- It allows structured, sequential execution of commands.
- Easier to extend and manage as all nodes (commands, operators) are clearly defined and interconnected.

#### **Subshells**:
- A subshell is a child process that runs its own shell, allowing isolated command execution. Subshells are commonly used for grouping commands (`(cmd1; cmd2)`), backgrounding processes (`cmd &`), or handling redirections.
- **Subshells** can introduce complications, especially for variable handling, as variables set in a subshell don’t affect the parent shell.
- Using subshells can simplify some parsing cases, such as when grouping commands with parentheses, but it adds overhead and complexity to the AST and execution model.

#### **Parsing Strategy Decision**:
- **Classic AST** will be our primary approach. It’s efficient and will handle most of the shell’s requirements.
- **Subshells** will be implemented only when necessary, such as when handling command grouping (e.g., `(cmd1; cmd2)`).
- This keeps the codebase cleaner, prevents unnecessary process creation, and simplifies variable management.

---

### 4. **Common Bugs, Exceptions, and Corner Cases**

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

### 5. **Real-World Use of ASTs**

ASTs are used extensively in programming languages, compilers, and shells for their flexibility and structured representation of complex syntaxes.

- **Compilers**: Languages like C, Python, and Java use ASTs to represent source code. After parsing the code into an AST, the compiler can analyze and generate machine code.
- **Bash and Zsh**: Both use ASTs internally to manage command execution, redirections, and pipes efficiently.
- **Programming Editors**: ASTs are used in editors for syntax highlighting, autocompletion, and error detection.

---

### 6. **Why Develop an AST for a Shell?**

Developing an AST is crucial for:

- **Managing Complexity**: Shell commands often have complex syntax, including nested operations, pipes, and logical operators. The AST simplifies managing this complexity.
- **Execution Optimization**: ASTs allow for optimization during execution. For example, short-circuit evaluation for logical operators (`&&`, `||`) can be easily implemented with an AST.
- **Extendability**: An AST can be extended to support new shell features, like additional logical operators or command grouping, without significant code restructuring.

---