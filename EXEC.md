# Minishell Execution Module Wiki

Welcome to the **Minishell Execution Module** wiki! This document provides an in-depth guide to understanding and implementing the execution (`exec`) part of the Minishell project. It covers the entire execution flow, from traversing the Abstract Syntax Tree (AST) to executing commands, handling redirections, pipelines, built-in commands, environment variables, error handling, and signal management. Additionally, it includes illustrative examples to demonstrate various execution scenarios.

## Table of Contents

1. [Overview](#1-overview)
2. [Execution Strategy](#2-execution-strategy)
   - [2.1 High-Level Steps](#21-high-level-steps)
   - [2.2 Detailed Steps](#22-detailed-steps)
     - [2.2.1 AST Traversal](#221-ast-traversal)
     - [2.2.2 Command Execution](#222-command-execution)
       - [Built-in Commands](#built-in-commands)
       - [External Commands](#external-commands)
     - [2.2.3 Redirections and Pipelines](#223-redirections-and-pipelines)
       - [Redirections](#redirections)
       - [Pipelines](#pipelines)
     - [2.2.4 Environment Management](#224-environment-management)
     - [2.2.5 Error Handling](#225-error-handling)
     - [2.2.6 Signal Handling](#226-signal-handling)
   - [2.3 Execution Flow Diagram](#23-execution-flow-diagram)
3. [Execution Flow Examples](#3-execution-flow-examples)
   - [Example 1: Simple Command](#example-1-simple-command)
   - [Example 2: Command with Output Redirection](#example-2-command-with-output-redirection)
   - [Example 3: Command with Input Redirection](#example-3-command-with-input-redirection)
   - [Example 4: Pipeline between Two Commands](#example-4-pipeline-between-two-commands)
   - [Example 5: Pipeline with Multiple Commands](#example-5-pipeline-with-multiple-commands)
   - [Example 6: Command with Append Redirection](#example-6-command-with-append-redirection)
   - [Example 7: Command with Here-Document Redirection](#example-7-command-with-here-document-redirection)
   - [Example 8: Logical AND Operator](#example-8-logical-and-operator)
   - [Example 9: Logical OR Operator](#example-9-logical-or-operator)
   - [Example 10: Complex Command with Pipes, Redirections, and Logical Operators](#example-10-complex-command-with-pipes-redirections-and-logical-operators)
4. [Integration with Existing Modules](#4-integration-with-existing-modules)
5. [Testing the Execution Module](#5-testing-the-execution-module)
   - [5.1 Unit Tests](#51-unit-tests)
   - [5.2 Example Test Case](#52-example-test-case)


---

## 1. Overview

The **execution module** is a core component of the Minishell project, responsible for interpreting and executing user commands. It processes the parsed commands represented as an Abstract Syntax Tree (AST) and handles various functionalities such as executing built-in commands, running external programs, managing input/output redirections, setting up pipelines, handling logical operators, managing environment variables, and ensuring robust error and signal handling.

---

## 2. Execution Strategy

The execution phase involves interpreting the AST to execute commands, manage built-ins, handle redirections and pipes, and manage environment variables. Here's a step-by-step strategy tailored to your existing project structure:

### **Importance of Prioritizing Pipe and Logical Operator Nodes**

#### **a. Environment Management in Forked Processes**

- **Forking and Environment Isolation:** When you encounter a pipe or a logical operator in the AST, you typically need to fork a new process to handle the execution of commands connected by these operators. Forking creates a child process that inherits the parent's environment but operates independently. Changes made to environment variables in the child process (like `cd` or `export`) do not affect the parent shell's environment.
  
- **Consistency of Environment:** If you process simple commands without considering whether they are part of a pipeline or a logical operation, you might inadvertently execute built-in commands in the parent process. This can lead to unexpected behavior, such as the current directory changing globally when executing `cd` within a pipeline.

#### **b. Handling Built-in Commands Appropriately**

- **Built-ins in Pipelines:** Built-in commands like `cd` or `export` behave differently when executed in a pipeline. For example, executing `cd` in a subshell (child process) won't change the directory of the parent shell. Recognizing when a built-in is part of a pipeline allows you to decide whether to execute it in the current shell or a child process based on the desired behavior.

- **Logical Operators Affect Execution Flow:** Logical operators (`&&`, `||`) determine whether subsequent commands should execute based on the success or failure of preceding commands. Properly handling these requires evaluating the exit status of commands, which is straightforward when commands are executed in separate processes.

### 2.1 High-Level Steps

1. **AST Traversal:** Traverse the AST to identify and process each node based on its type.
2. **Command Execution:**
   - **Built-in Commands:** Handle internally without spawning new processes.
   - **External Commands:** Use `fork()`, `execve()`, and `waitpid()` to execute.
3. **Redirections and Pipelines:** Set up input/output redirections and inter-process communication via pipes.
4. **Environment Management:** Ensure environment variables are correctly passed and managed.
5. **Error Handling:** Implement robust error checking and handling mechanisms.
6. **Signal Handling:** Manage signals appropriately during execution.

### 2.2 Detailed Steps

#### 2.2.1 AST Traversal

- **Approach:** Implement a recursive traversal of the AST. Depending on the node type, perform actions such as executing commands, setting up pipes, handling redirections, etc.
- **Function:** `ms_execute_ast(t_ast_node *node, t_shell *shell)`

#### 2.2.2 Command Execution

##### Built-in Commands

- **Identification:** Check if the command is a built-in (e.g., `cd`, `echo`, `pwd`, etc.).
- **Execution:** Execute the built-in directly within the shell without spawning a new process.
- **Function Example:** `ms_execute_builtin(t_cmd_node *cmd, t_shell *shell)`

##### External Commands

- **Execution Flow:**
  1. **Fork a New Process:** Use `fork()` to create a child process.
  2. **In Child Process:**
     - **Set Up Redirections:** Apply any input/output redirections.
     - **Execute Command:** Use `execve()` to run the external command.
  3. **In Parent Process:**
     - **Wait for Child:** Use `waitpid()` to wait for the child process to finish.
- **Function Example:** `ms_execute_external(t_cmd_node *cmd, t_shell *shell)`

#### 2.2.3 Redirections and Pipelines

##### Redirections

- **Types:** Input (`<`), output (`>`), append (`>>`), here-document (`<<`).
- **Setup:** Before executing a command, set up the necessary file descriptors using `dup2()`, `open()`, etc.
- **Function Example:** `ms_handle_redirections(t_redirect_node *redir, t_shell *shell)`

##### Pipelines

- **Setup:** Create pipes using `pipe()`, connect the output of one command to the input of the next.
- **Execution Flow:** For each command in the pipeline, fork a new process and set up the appropriate file descriptors.
- **Function Example:** `ms_execute_pipeline(t_pipe_node *pipe_node, t_shell *shell)`

#### 2.2.4 Environment Management

- **Environment Variables:**
  - **Access:** Use `t_env_data` within `t_shell` to manage environment variables.
  - **Pass to Executables:** Ensure that the environment is correctly passed to external commands via the `execve()` function.
- **Function Example:** `ms_get_envp(t_env_data *env_data)`

#### 2.2.5 Error Handling

- **Robustness:** After each critical operation (e.g., `fork()`, `execve()`, `open()`), check for errors and handle them gracefully.
- **Reporting:** Use `perror()` or custom error messages to inform the user of issues.
- **Function Example:** Centralized error handling functions, e.g., `ms_handle_error(const char *msg)`

#### 2.2.6 Signal Handling

- **During Execution:** Ensure that signals like `Ctrl-C` and `Ctrl-\` are handled appropriately during command execution.
- **Function Example:** Modify or reuse existing signal handling functions from `minishell.h`.

### 2.3 Execution Flow Diagram

Below is a schematic representation of the refined execution flow, prioritizing pipes and logical operators to ensure proper environment management:

```plaintext
ms_execute_ast(node, shell)
    |
    +-- if node is PIPE or LOGICAL_OPERATOR:
    |       execute_pipeline_or_logic(node, shell)
    |
    +-- else if node is COMMAND:
    |       if built-in and not part of PIPE or LOGIC:
    |           execute_builtin(cmd, shell)
    |       else:
    |           execute_external(cmd, shell)
    |
    +-- if node has REDIRECTION:
            handle_redirections(redir_node, shell)
```

---

## 3. Execution Flow Examples

To illustrate the execution strategy, let's explore ten different command scenarios, ranging from simple commands to complex combinations involving pipes, redirections, here-documents, and logical operators.

### Example 1: Simple Command

**Command:** `ls -la`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_COMMAND`
   - Command: `ls` with arguments `-la`
2. **Command Execution:**
   - Identify as an external command.
   - Fork a child process.
3. **Child Process:**
   - Execute `ls -la` using `execve()`.
4. **Parent Process:**
   - Wait for the child process to finish.
   - Retrieve the exit status.

**Outcome:** Lists all files in the current directory in long format, including hidden files.

---

### Example 2: Command with Output Redirection

**Command:** `echo "Hello, World!" > hello.txt`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_COMMAND` with a redirection (`NODE_REDIRECT_OUT`)
   - Command: `echo` with argument `"Hello, World!"`
   - Redirection: Output redirected to `hello.txt`
2. **Redirection Handling:**
   - Open `hello.txt` with flags `O_WRONLY | O_CREAT | O_TRUNC`.
   - Use `dup2()` to redirect `STDOUT_FILENO` to the file descriptor of `hello.txt`.
3. **Command Execution:**
   - Identify `echo` as a built-in command.
   - Execute `ms_execute_builtin()` within the parent process.
4. **Outcome:** Writes "Hello, World!" to `hello.txt`, overwriting the file if it exists or creating it otherwise.

---

### Example 3: Command with Input Redirection

**Command:** `wc -l < hello.txt`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_COMMAND` with a redirection (`NODE_REDIRECT_IN`)
   - Command: `wc` with argument `-l`
   - Redirection: Input redirected from `hello.txt`
2. **Redirection Handling:**
   - Open `hello.txt` with flag `O_RDONLY`.
   - Use `dup2()` to redirect `STDIN_FILENO` to the file descriptor of `hello.txt`.
3. **Command Execution:**
   - Identify `wc` as an external command.
   - Fork a child process.
4. **Child Process:**
   - Execute `wc -l` using `execve()`.
5. **Parent Process:**
   - Wait for the child process to finish.
   - Retrieve the exit status.

**Outcome:** Counts the number of lines in `hello.txt` and outputs the result.

---

### Example 4: Pipeline Between Two Commands

**Command:** `ls -la | grep ".c"`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_PIPE`
   - Left Child: `NODE_COMMAND` (`ls -la`)
   - Right Child: `NODE_COMMAND` (`grep ".c"`)
2. **Pipeline Handling:**
   - Create a pipe using `pipe()`.
   - Fork the first child process for `ls -la`.
3. **First Child Process (`ls -la`):**
   - Redirect `STDOUT_FILENO` to the write end of the pipe using `dup2()`.
   - Close unused file descriptors.
   - Execute `ls -la` using `execve()`.
4. **Fork the Second Child Process for `grep ".c"`:**
   - Redirect `STDIN_FILENO` to the read end of the pipe using `dup2()`.
   - Close unused file descriptors.
   - Execute `grep ".c"` using `execve()`.
5. **Parent Process:**
   - Close both ends of the pipe.
   - Wait for both child processes to finish.
   - Retrieve the exit status of `grep ".c"`.

**Outcome:** Lists all `.c` files in the current directory with detailed information.

---

### Example 5: Pipeline with Multiple Commands

**Command:** `cat file.txt | grep "error" | sort`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_PIPE`
   - Left Child: `NODE_PIPE`
     - Left Child: `NODE_COMMAND` (`cat file.txt`)
     - Right Child: `NODE_COMMAND` (`grep "error"`)
   - Right Child: `NODE_COMMAND` (`sort`)
2. **First Pipeline Handling (`cat file.txt | grep "error"`):**
   - Create a pipe.
   - Fork child for `cat file.txt`:
     - Redirect `STDOUT_FILENO` to the pipe's write end.
     - Execute `cat file.txt`.
   - Fork child for `grep "error"`:
     - Redirect `STDIN_FILENO` to the pipe's read end.
     - Execute `grep "error"`.
3. **Second Pipeline Handling (`grep "error" | sort`):**
   - Create another pipe.
   - Fork child for `grep "error"`:
     - Redirect `STDOUT_FILENO` to the new pipe's write end.
     - Execute `grep "error"`.
   - Fork child for `sort`:
     - Redirect `STDIN_FILENO` to the new pipe's read end.
     - Execute `sort`.
4. **Parent Process:**
   - Close all pipe file descriptors.
   - Wait for all child processes to finish.
   - Retrieve the exit status of `sort`.

**Outcome:** Reads `file.txt`, filters lines containing "error", sorts them, and displays the sorted list.

---

### Example 6: Command with Append Redirection

**Command:** `echo "New Entry" >> log.txt`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_COMMAND` with a redirection (`NODE_REDIRECT_APPEND`)
   - Command: `echo` with argument `"New Entry"`
   - Redirection: Output appended to `log.txt`
2. **Redirection Handling:**
   - Open `log.txt` with flags `O_WRONLY | O_CREAT | O_APPEND`.
   - Use `dup2()` to redirect `STDOUT_FILENO` to the file descriptor of `log.txt`.
3. **Command Execution:**
   - Identify `echo` as a built-in command.
   - Execute `ms_execute_builtin()` within the parent process.
4. **Outcome:** Appends "New Entry" to `log.txt` without altering existing content.

---

### Example 7: Command with Here-Document Redirection

**Command:** `grep "start" << EOF`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_COMMAND` with a redirection (`NODE_REDIRECT_HEREDOC`)
   - Command: `grep` with argument `"start"`
   - Redirection: Here-document with delimiter `EOF`
2. **Redirection Handling:**
   - Read input from the user until the delimiter `EOF` is encountered.
   - Create a temporary file or pipe to hold the input data.
   - Use `dup2()` to redirect `STDIN_FILENO` to the temporary input source.
3. **Command Execution:**
   - Identify `grep` as an external command.
   - Fork a child process.
4. **Child Process:**
   - Execute `grep "start"` using `execve()`.
5. **Parent Process:**
   - Wait for the child process to finish.
   - Retrieve the exit status.
6. **Outcome:** Filters lines containing "start" from the provided here-document input.

**Note:** Implementing here-documents involves more intricate handling of input streams, which may require additional functions to manage temporary data sources.

---

### Example 8: Logical AND Operator

**Command:** `mkdir new_folder && cd new_folder`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_LOGICAL_OPERATOR` (`NODE_AND`)
   - Left Child: `NODE_COMMAND` (`mkdir new_folder`)
   - Right Child: `NODE_COMMAND` (`cd new_folder`)
2. **Logical Operator Handling:**
   - Execute the left command `mkdir new_folder`.
     - Identify as an external command.
     - Fork a child process.
     - Execute `mkdir new_folder` using `execve()`.
   - Check the exit status of `mkdir new_folder`.
   - Since it's a logical AND (`&&`), execute `cd new_folder` only if `mkdir` succeeds (exit status `0`).
3. **Command Execution (`cd new_folder`):**
   - Identify `cd` as a built-in command.
   - Execute `ms_execute_builtin()` within the parent process.
4. **Outcome:** Creates `new_folder` and changes the current directory to `new_folder` only if the directory creation is successful.

---

### Example 9: Logical OR Operator

**Command:** `cd nonexistent_dir || echo "Directory does not exist"`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_LOGICAL_OPERATOR` (`NODE_OR`)
   - Left Child: `NODE_COMMAND` (`cd nonexistent_dir`)
   - Right Child: `NODE_COMMAND` (`echo "Directory does not exist"`)
2. **Logical Operator Handling:**
   - Execute the left command `cd nonexistent_dir`.
     - Identify as a built-in command.
     - Execute `ms_execute_builtin()` within the parent process.
   - Check the exit status of `cd nonexistent_dir`.
   - Since it's a logical OR (`||`), execute `echo "Directory does not exist"` only if `cd` fails (non-zero exit status).
3. **Command Execution (`echo "Directory does not exist"`):**
   - Identify `echo` as a built-in command.
   - Execute `ms_execute_builtin()` within the parent process.
4. **Outcome:** Attempts to change directory to `nonexistent_dir`. If it fails, outputs "Directory does not exist".

---

### Example 10: Complex Command with Pipes, Redirections, and Logical Operators

**Command:** `cat < input.txt | grep "error" && echo "Errors found" > errors.log || echo "No errors"`

**Execution Steps:**

1. **AST Traversal:**
   - Node Type: `NODE_LOGICAL_OPERATOR` (`NODE_AND`)
   - Left Child: `NODE_PIPE`
     - Left Child: `NODE_COMMAND` (`cat < input.txt`)
       - Redirection: Input from `input.txt`
     - Right Child: `NODE_COMMAND` (`grep "error"`)
   - Right Child: `NODE_LOGICAL_OPERATOR` (`NODE_OR`)
     - Left Child: `NODE_COMMAND` (`echo "Errors found" > errors.log`)
       - Redirection: Output to `errors.log`
     - Right Child: `NODE_COMMAND` (`echo "No errors"`)
2. **Logical Operator Handling (`&&`):**
   - Execute the left side: `cat < input.txt | grep "error"`
     - **Pipeline Handling:**
       - **Redirection in `cat`:**
         - Open `input.txt` with `O_RDONLY`.
         - Redirect `STDIN_FILENO` to `input.txt` using `dup2()`.
       - **Fork Processes:**
         - Fork child for `cat`:
           - Execute `cat` with input from `input.txt`.
         - Fork child for `grep "error"`:
           - Redirect `STDIN_FILENO` to the pipe's read end.
           - Execute `grep "error"`.
     - Wait for both child processes to finish.
     - Check the exit status of `grep "error"`.
   - Since it's a logical AND (`&&`), execute `echo "Errors found" > errors.log` only if the pipeline succeeds (exit status `0`).
3. **Command Execution (`echo "Errors found" > errors.log`):**
   - Handle redirection:
     - Open `errors.log` with `O_WRONLY | O_CREAT | O_TRUNC`.
     - Redirect `STDOUT_FILENO` to `errors.log` using `dup2()`.
   - Execute `echo` as a built-in command within the parent process.
4. **Logical OR Handling (`|| echo "No errors"`):**
   - If the pipeline fails (non-zero exit status), execute `echo "No errors"`.
     - Handle as a built-in command.
5. **Outcome:**
   - If `grep "error"` finds matches, "Errors found" is written to `errors.log`.
   - If no matches are found, "No errors" is displayed.

**Visualization:**

```plaintext
+-------------------+
| Logical AND (&&)   |
+---------+---------+
          |
          v
    +-----+-----+
    |   PIPE    |
    +-----+-----+
          |
   +------+------+
   |             |
   v             v
+----+----+   +----+----+
| cat <   |   | grep    |
| input.txt | | "error" |
+----+----+   +----+----+
          |
          v
+---------+---------+
| Logical OR (||)    |
+---------+---------+
          |
          v
    +-----+-----+
    | echo      |
    | "No errors"|
    +-----------+
```

---

## 4. Integration with Existing Modules

The execution module seamlessly integrates with existing modules such as **Tokenization** and **AST Parsing**. Here's how the components interact:

1. **Tokenization:** User input is first tokenized into a linked list of tokens using the tokenizer.
2. **AST Parsing:** The tokenizer's output is then parsed into an AST representing the command structure.
3. **Execution:** The execution module traverses the AST and executes the commands accordingly.

**`main.c` Example:**

```c
#include "minishell.h"
#include "tokenize.h"
#include "ast.h"
#include "exec.h"

int	main(int argc, char **argv, char **envp)
{
    t_shell		*shell;
    t_token		*tokens;
    t_ast_node	*ast;

    shell = ms_init_shell(argc, argv, envp);
    ms_init_std_signal();
    while (1)
    {
        shell->user_input = ms_get_user_input(shell);
        if (!shell->user_input)
            break;
        tokens = ms_tokenize(shell->user_input, shell->gcl);
        if (!tokens)
        {
            free(shell->user_input);
            continue;
        }
        ast = ms_parse_tokens(tokens, shell->gcl);
        ms_execute_ast(ast, shell);
        free(shell->user_input);
    }
    ms_stop_std_signal();
    gc_collect(); // Clean up allocated memory
    return (shell->error_code);
}
```

---

## 5. Testing the Execution Module

Ensuring the reliability and correctness of the execution module is paramount. The project utilizes the **Check** framework and **CTest** for unit testing.

### 5.1 Unit Tests

- **Built-in Commands:** Verify correct behavior of built-ins like `cd`, `echo`, `pwd`, etc.
- **External Commands:** Test execution of standard external commands like `ls`, `pwd`.
- **Redirections:** Ensure input/output redirections work as intended.
- **Pipelines:** Test pipelines connecting multiple commands.
- **Logical Operators:** Verify conditional execution using `&&` and `||`.
- **Subshells:** Test execution within subshells.

### 5.2 Example Test Case

**`test_execute_builtin_cd.c`**

```c
#include <check.h>
#include "exec.h"

/**
 * Test successful execution of the 'cd' built-in command.
 */
START_TEST(test_builtin_cd_success)
{
    t_shell *shell = ms_init_shell(0, NULL, NULL);
    t_cmd_node cmd;
    
    cmd.argv = (char *[]){"cd", "/tmp", NULL};
    cmd.argc = 2;
    
    int status = ms_execute_builtin(&cmd, shell);
    ck_assert_int_eq(status, 0);
    char *cwd = getcwd(NULL, 0);
    ck_assert_str_eq(cwd, "/tmp");
    free(cwd);
    gc_collect();
}
END_TEST

/**
 * Test failure of the 'cd' built-in command with a non-existent directory.
 */
START_TEST(test_builtin_cd_failure)
{
    t_shell *shell = ms_init_shell(0, NULL, NULL);
    t_cmd_node cmd;
    
    cmd.argv = (char *[]){"cd", "/nonexistent", NULL};
    cmd.argc = 2;
    
    int status = ms_execute_builtin(&cmd, shell);
    ck_assert_int_ne(status, 0);
    gc_collect();
}
END_TEST

/**
 * Suite setup for execute module tests.
 */
Suite *execute_suite(void)
{
    Suite *s;
    TCase *tc_core;

    s = suite_create("Execute");
    tc_core = tcase_create("Core");

    tcase_add_test(tc_core, test_builtin_cd_success);
    tcase_add_test(tc_core, test_builtin_cd_failure);
    suite_add_tcase(s, tc_core);
    return (s);
}

int	main(void)
{
    int number_failed;
    Suite *s;
    SRunner *sr;

    s = execute_suite();
    sr = srunner_create(s);
    srunner_run_all(sr, CK_NORMAL);
    number_failed = srunner_ntests_failed(sr);
    srunner_free(sr);
    return (number_failed == 0) ? EXIT_SUCCESS : EXIT_FAILURE;
}
```

---
Certainly! Let's encapsulate the code into functions to improve modularity and reusability. Below is how you can structure the code:

```c
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>
#include <stdio.h>

/**
 * ms_wait_for_children - Waits for all child processes to finish.
 * @last_pid: The process ID of the last command in the pipeline.
 * @num_children: The number of child processes to wait for.
 *
 * This function waits for all child processes to terminate.
 * It captures the exit status of the last command in the pipeline.
 *
 * Return: The exit status of the last command, or -1 on error.
 */
int ms_wait_for_children(pid_t last_pid, int num_children) {
    int status;
    int final_exit_status = 0;

    while (num_children > 0) {
        pid_t pid = waitpid(-1, &status, 0);
        if (pid == -1) {
            perror("waitpid failed");
            return -1;
        }
        if (pid == last_pid) {
            if (WIFEXITED(status)) {
                final_exit_status = WEXITSTATUS(status);
            } else if (WIFSIGNALED(status)) {
                final_exit_status = 128 + WTERMSIG(status);
            }
        }
        num_children--;
    }

    return final_exit_status;
}
```

**Explanation:**

- **`ms_wait_for_children` Function:**
  - **Purpose:** Waits for all child processes to finish and captures the exit status of the last command.
  - **Parameters:**
    - `pid_t last_pid`: The PID of the last command in the pipeline.
    - `int num_children`: The total number of child processes to wait for.
  - **Return Value:** The exit status of the last command, or `-1` if an error occurs.
  - **Logic:**
    - Uses `waitpid(-1, &status, 0)` to wait for any child process.
    - Decrements `num_children` after each child process terminates.
    - Checks if the terminated child process is the last command and captures its exit status.
    - Handles both normal termination and signal-induced termination.

**Integrating the Function into Your Pipeline Execution Code:**

Here's how you might use `ms_wait_for_children` within your pipeline execution function:

```c
int ms_execute_pipeline(t_pipe_node *pipe_node, t_shell *shell) {
    int pipefd[2];
    pid_t pid1, pid2;
    int num_children = 0;
    pid_t last_pid;

    if (pipe(pipefd) == -1) {
        ms_handle_error("pipe failed");
        return 1;
    }

    // Fork the first child process
    pid1 = fork();
    if (pid1 < 0) {
        ms_handle_error("fork failed");
        return 1;
    }
    if (pid1 == 0) {
        // Child 1: Left Command
        dup2(pipefd[1], STDOUT_FILENO); // Redirect stdout to pipe write end
        close(pipefd[0]); // Close unused read end
        close(pipefd[1]);
        ms_execute_ast(pipe_node->left, shell);
        exit(EXIT_FAILURE); // In case ms_execute_ast returns
    }
    num_children++;

    // Fork the second child process
    pid2 = fork();
    if (pid2 < 0) {
        ms_handle_error("fork failed");
        return 1;
    }
    if (pid2 == 0) {
        // Child 2: Right Command
        dup2(pipefd[0], STDIN_FILENO); // Redirect stdin to pipe read end
        close(pipefd[1]); // Close unused write end
        close(pipefd[0]);
        ms_execute_ast(pipe_node->right, shell);
        exit(EXIT_FAILURE); // In case ms_execute_ast returns
    }
    num_children++;
    last_pid = pid2; // The last command's PID

    // Parent Process
    close(pipefd[0]);
    close(pipefd[1]);

    // Wait for all child processes
    int exit_status = ms_wait_for_children(last_pid, num_children);
    if (exit_status == -1) {
        // Handle error
        return 1;
    }
    return exit_status;
}
```

**Explanation:**

- **`ms_execute_pipeline` Function:**
  - Forks child processes for each command in the pipeline.
  - Sets up the appropriate file descriptor redirections.
  - Keeps track of the number of child processes and the PID of the last command.
  - Uses `ms_wait_for_children` to wait for all child processes and retrieve the exit status.

**Handling Multiple Commands in a Pipeline:**

For pipelines with more than two commands, you can generalize the approach:

```c
int ms_execute_multi_pipeline(t_ast_node *pipeline, t_shell *shell) {
    int num_children = 0;
    pid_t last_pid;
    int prev_fd = -1; // Previous pipe read end

    while (pipeline) {
        int pipefd[2];
        if (pipeline->next) {
            if (pipe(pipefd) == -1) {
                ms_handle_error("pipe failed");
                return 1;
            }
        } else {
            // Last command; no pipe needed
            pipefd[0] = -1;
            pipefd[1] = -1;
        }

        pid_t pid = fork();
        if (pid < 0) {
            ms_handle_error("fork failed");
            return 1;
        }
        if (pid == 0) {
            // Child Process
            if (prev_fd != -1) {
                dup2(prev_fd, STDIN_FILENO); // Read from previous pipe
                close(prev_fd);
            }
            if (pipefd[1] != -1) {
                dup2(pipefd[1], STDOUT_FILENO); // Write to current pipe
                close(pipefd[1]);
            }
            if (pipefd[0] != -1)
                close(pipefd[0]);

            ms_execute_ast(pipeline->command, shell);
            exit(EXIT_FAILURE);
        }
        // Parent Process
        num_children++;
        last_pid = pid;

        if (prev_fd != -1)
            close(prev_fd);
        if (pipefd[1] != -1)
            close(pipefd[1]);

        prev_fd = pipefd[0];
        pipeline = pipeline->next;
    }

    if (prev_fd != -1)
        close(prev_fd);

    // Wait for all child processes
    int exit_status = ms_wait_for_children(last_pid, num_children);
    if (exit_status == -1) {
        // Handle error
        return 1;
    }
    return exit_status;
}
```

**Explanation:**

- **`ms_execute_multi_pipeline` Function:**
  - Iterates over each command in the pipeline.
  - Sets up pipes between commands.
  - Forks a child process for each command.
  - Manages file descriptors to ensure correct data flow.
  - Keeps track of the number of child processes and the PID of the last command.
  - Uses `ms_wait_for_children` to wait for all child processes.

**Note:**

- You may need to adjust data structures (like `t_ast_node` and `pipeline->next`) to fit your implementation.
- Ensure proper error handling and resource cleanup to prevent leaks and zombie processes.

**Example Usage:**

Suppose you have the command `cat | cat | ls`, and you parse it into a linked list of commands. You can execute it as follows:

```c
int ms_execute_pipeline_command(t_ast_node *pipeline, t_shell *shell) {
    return ms_execute_multi_pipeline(pipeline, shell);
}
```

**Summary of Steps:**

1. **Parsing the Pipeline:**
   - Parse the input command into a series of AST nodes representing each command in the pipeline.
   
2. **Executing the Pipeline:**
   - Use `ms_execute_multi_pipeline` to execute the pipeline.
   - This function handles setting up pipes, forking child processes, and managing file descriptors.

3. **Waiting for Child Processes:**
   - Use `ms_wait_for_children` to wait for all child processes to finish.
   - Captures the exit status of the last command in the pipeline.

4. **Returning the Exit Status:**
   - The exit status of the last command is used as the exit status of the entire pipeline.

**Additional Helper Functions:**

You may also consider adding helper functions for:

- **Counting Commands in a Pipeline:**
  ```c
  int count_commands_in_pipeline(t_ast_node *pipeline) {
      int count = 0;
      while (pipeline) {
          count++;
          pipeline = pipeline->next;
      }
      return count;
  }
  ```

- **Closing File Descriptors:**
  ```c
  void close_pipe(int pipefd[2]) {
      if (pipefd[0] != -1)
          close(pipefd[0]);
      if (pipefd[1] != -1)
          close(pipefd[1]);
  }
  ```

**Integrating into Your Shell:**

Ensure that your shell's main execution loop correctly identifies pipelines and uses the appropriate execution functions.

- **For Single Commands:**
  - Use `ms_execute_command`.

- **For Pipelines:**
  - Use `ms_execute_pipeline` or `ms_execute_multi_pipeline`.

- **For Logical Operators:**
  - Use `ms_execute_logical`.

**Testing:**

- Test with simple pipelines like `ls | grep txt`.
- Test with multiple commands like `cat | cat | ls`.
- Ensure that built-in commands within pipelines behave as expected.

**Conclusion:**

By encapsulating the waiting mechanism into `ms_wait_for_children`, you simplify the management of child processes and ensure that the shell accurately captures the exit status of the last command in a pipeline.

Let me know if you need further assistance or clarification on any part of the code!