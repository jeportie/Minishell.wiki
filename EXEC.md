
## Execution Strategy

The execution phase involves interpreting the AST to execute commands, manage built-ins, handle redirections and pipes, and manage environment variables. Here's a step-by-step strategy tailored to your existing project structure:

### **1 High-Level Steps**

1. **AST Traversal:** Traverse the AST to identify and process each node based on its type.
2. **Command Execution:**
   - **Built-in Commands:** Handle internally without spawning new processes.
   - **External Commands:** Use `fork()`, `execve()`, and `waitpid()` to execute.
3. **Redirections and Pipelines:** Set up input/output redirections and inter-process communication via pipes.
4. **Environment Management:** Ensure environment variables are correctly passed and managed.
5. **Error Handling:** Implement robust error checking and handling mechanisms.
6. **Signal Handling:** Manage signals appropriately during execution.

### **2 Detailed Steps**

#### **2.1 AST Traversal**

- **Approach:** Implement a recursive traversal of the AST. Depending on the node type, perform actions such as executing commands, setting up pipes, handling redirections, etc.
- **Function:** `ms_execute_ast(t_ast_node *node, t_shell *shell)`

#### **2.2 Command Execution**

- **Built-in Commands:**
  - **Identification:** Check if the command is a built-in (e.g., `cd`, `echo`, `pwd`, etc.).
  - **Execution:** Execute the built-in directly within the shell without spawning a new process.
  - **Function Example:** `ms_execute_builtin(t_cmd_node *cmd, t_shell *shell)`

- **External Commands:**
  - **Execution Flow:**
    1. **Fork a New Process:** Use `fork()` to create a child process.
    2. **In Child Process:**
       - **Set Up Redirections:** Apply any input/output redirections.
       - **Execute Command:** Use `execve()` to run the external command.
    3. **In Parent Process:**
       - **Wait for Child:** Use `waitpid()` to wait for the child process to finish.
  - **Function Example:** `ms_execute_external(t_cmd_node *cmd, t_shell *shell)`

#### **2.3 Redirections and Pipelines**

- **Redirections:**
  - **Types:** Input (`<`), output (`>`), append (`>>`), here-document (`<<`).
  - **Setup:** Before executing a command, set up the necessary file descriptors using `dup2()`, `open()`, etc.
  - **Function Example:** `ms_handle_redirections(t_redirect_node *redir, t_shell *shell)`

- **Pipelines:**
  - **Setup:** Create pipes using `pipe()`, connect the output of one command to the input of the next.
  - **Execution Flow:** For each command in the pipeline, fork a new process and set up the appropriate file descriptors.
  - **Function Example:** `ms_execute_pipeline(t_pipe_node *pipe_node, t_shell *shell)`

#### **2.4 Environment Management**

- **Environment Variables:**
  - **Access:** Use `t_env_data` within `t_shell` to manage environment variables.
  - **Pass to Executables:** Ensure that the environment is correctly passed to external commands via the `execve()` function.
  - **Function Example:** `ms_get_envp(t_env_data *env_data)`

#### **2.5 Error Handling**

- **Robustness:** After each critical operation (e.g., `fork()`, `execve()`, `open()`), check for errors and handle them gracefully.
- **Reporting:** Use `perror()` or custom error messages to inform the user of issues.
- **Function Example:** Centralized error handling functions, e.g., `ms_handle_error(const char *msg)`

#### **2.6 Signal Handling**

- **During Execution:** Ensure that signals like `Ctrl-C` and `Ctrl-\` are handled appropriately during command execution.
- **Function Example:** Modify or reuse existing signal handling functions from `minishell.h`.

### **3 Execution Flow Diagram**

```
ms_execute_ast(node, shell)
    |
    +-- if node is COMMAND:
    |       if built-in:
    |           execute_builtin(cmd, shell)
    |       else:
    |           execute_external(cmd, shell)
    |
    +-- if node is PIPE:
    |       execute_pipeline(pipe_node, shell)
    |
    +-- if node is REDIRECTION:
    |       handle_redirections(redir_node, shell)
    |
    +-- if node is LOGICAL_OPERATOR:
    |       execute_logical(logic_node, shell)
    |
    +-- if node is SUBSHELL:
            execute_subshell(subshell_node, shell)
```


