# Minishell Execution Module Wiki

Welcome to the **Minishell Execution Module** wiki! This document provides a comprehensive guide to understanding and implementing the execution (`exec`) part of the Minishell project. It covers the entire execution flow, from traversing the Abstract Syntax Tree (AST) to executing commands, handling redirections, pipelines, built-in commands, environment variables, and more. 

## Table of Contents

1. [Overview](#1-overview)
2. [Execution Flow](#2-execution-flow)
   - [High-Level Execution Steps](#21-high-level-execution-steps)
   - [Execution Flow Diagram](#22-execution-flow-diagram)
3. [AST Traversal](#3-ast-traversal)
   - [Recursive Traversal](#31-recursive-traversal)
   - [Code Example](#32-code-example)
4. [Command Execution](#4-command-execution)
   - [Built-in Commands](#41-built-in-commands)
     - [Implementation](#411-implementation)
     - [Code Example](#412-code-example)
   - [External Commands](#42-external-commands)
     - [Implementation](#421-implementation)
     - [Code Example](#422-code-example)
5. [Handling Redirections](#5-handling-redirections)
   - [Types of Redirections](#51-types-of-redirections)
   - [Implementation](#52-implementation)
   - [Code Example](#53-code-example)
6. [Handling Pipelines](#6-handling-pipelines)
   - [Pipeline Mechanism](#61-pipeline-mechanism)
   - [Implementation](#62-implementation)
   - [Code Example](#63-code-example)
7. [Logical Operators](#7-logical-operators)
   - [Types of Logical Operators](#71-types-of-logical-operators)
   - [Implementation](#72-implementation)
   - [Code Example](#73-code-example)
8. [Subshells](#8-subshells)
   - [Subshell Mechanism](#81-subshell-mechanism)
   - [Implementation](#82-implementation)
   - [Code Example](#83-code-example)
9. [Environment Variable Management](#9-environment-variable-management)
   - [Environment Structure](#91-environment-structure)
   - [Implementation](#92-implementation)
   - [Code Example](#93-code-example)
10. [Error Handling](#10-error-handling)
    - [Implementation](#101-implementation)
    - [Code Example](#102-code-example)
11. [Signal Handling](#11-signal-handling)
    - [Implementation](#111-implementation)
    - [Code Example](#112-code-example)
12. [Integration with Existing Modules](#12-integration-with-existing-modules)
13. [Testing the Execution Module](#13-testing-the-execution-module)
    - [Unit Tests](#131-unit-tests)
    - [Example Test Case](#132-example-test-case)
14. [Makefile Configuration](#14-makefile-configuration)
15. [Summary](#15-summary)

---

## 1. Overview

The execution module is responsible for interpreting the parsed commands (represented as an AST) and executing them accordingly. It handles built-in commands, external programs, redirections, pipelines, logical operators, subshells, environment variables, error handling, and signal management. The module ensures that user commands are executed accurately and efficiently, mimicking the behavior of standard Unix shells like `bash` or `sh`.

---

## 2. Execution Flow

### 2.1 High-Level Execution Steps

The execution process involves several key steps:

1. **AST Traversal:** Recursively navigate the AST to process each node based on its type.
2. **Command Execution:**
   - **Built-in Commands:** Execute internally without spawning new processes.
   - **External Commands:** Use `fork()`, `execve()`, and `waitpid()` to execute.
3. **Redirections and Pipelines:** Set up input/output redirections and inter-process communication via pipes.
4. **Logical Operators:** Handle conditional execution (`&&`, `||`).
5. **Subshells:** Execute commands within a subshell context.
6. **Environment Management:** Ensure environment variables are correctly managed and passed to executed commands.
7. **Error Handling:** Implement robust error checking and reporting.
8. **Signal Handling:** Manage signals appropriately during execution.

### 2.2 Execution Flow Diagram

Below is a schematic representation of the execution flow:

```plaintext
+-------------------+
|  User Input       |
+---------+---------+
          |
          v
+---------+---------+
| Tokenization      |
+---------+---------+
          |
          v
+---------+---------+
| AST Parsing       |
+---------+---------+
          |
          v
+---------+---------+
| Execute AST        |
+---------+---------+
          |
          v
+---------+---------+
| Traverse AST Node  |
| - Determine Type   |
| - Execute Accordingly|
+---------+---------+
          |
          +--------------------------------------------+
          |                                            |
          v                                            v
+---------+---------+                        +---------+---------+
| Command Execution |                        | Handle Redirections|
+---------+---------+                        +---------+---------+
          |                                            |
          |                                            |
          v                                            v
+---------+---------+                        +---------+---------+
| Built-in or      |                        | Setup File         |
| External Command |                        | Descriptors        |
+---------+---------+                        +---------+---------+
          |                                            |
          v                                            v
+---------+---------+                        +---------+---------+
| Execute Command   |                        | Continue Execution |
+---------+---------+                        +--------------------+
          |
          v
+---------+---------+
| Handle Pipelines  |
+-------------------+
```

---

## 3. AST Traversal

### 3.1 Recursive Traversal

The core of the execution module is the ability to traverse the AST recursively. Each node in the AST represents a specific operation or command. The traversal involves:

1. **Identify Node Type:** Determine the type of the current AST node (e.g., command, pipe, redirection).
2. **Process Node:** Execute actions based on the node type.
3. **Recurse:** For nodes with child nodes (e.g., pipes, logical operators), recursively traverse and execute the child nodes.

### 3.2 Code Example

**`exec.c`**

```c
#include "exec.h"

/**
 * ms_execute_ast - Executes the AST starting from the given node.
 * @node: The current AST node.
 * @shell: The shell state containing environment and other data.
 *
 * Return: Status code of execution.
 */
int	ms_execute_ast(t_ast_node *node, t_shell *shell)
{
	int	status = 0;

	if (!node)
		return (0);

	switch (node->type)
	{
		case NODE_COMMAND:
			status = ms_execute_command(&node->data.command, shell);
			break;
		case NODE_PIPE:
			status = ms_execute_pipeline(&node->data.pipe, shell);
			break;
		case NODE_REDIRECT_IN:
		case NODE_REDIRECT_OUT:
		case NODE_REDIRECT_APPEND:
		case NODE_REDIRECT_HEREDOC:
			status = ms_handle_redirections(&node->data.redirect, shell);
			break;
		case NODE_AND:
		case NODE_OR:
			status = ms_execute_logical(&node->data.logic, shell);
			break;
		case NODE_SUBSHELL:
			status = ms_execute_subshell(&node->data.subshell, shell);
			break;
		default:
			ms_handle_error("Unknown AST node type");
			status = 1;
			break;
	}
	return (status);
}
```

---

## 4. Command Execution

Commands in Minishell can be either built-in commands or external executables. The execution module differentiates between these two types and handles them accordingly.

### 4.1 Built-in Commands

Built-in commands are executed directly within the shell process without spawning new child processes. Examples include `cd`, `echo`, `pwd`, `export`, `unset`, `env`, and `exit`.

#### 4.1.1 Implementation

1. **Identify Built-in:** Check if the command is a built-in using a helper function.
2. **Execute Built-in:** Call the corresponding built-in function to perform the operation.

#### 4.1.2 Code Example

**`execute_command.c`**

```c
#include "exec.h"

/**
 * ms_execute_command - Executes a command node.
 * @cmd: The command node containing arguments.
 * @shell: The shell state.
 *
 * Return: Status code of execution.
 */
int	ms_execute_command(t_cmd_node *cmd, t_shell *shell)
{
	if (ms_is_builtin(cmd->argv[0]))
		return (ms_execute_builtin(cmd, shell));
	else
		return (ms_execute_external(cmd, shell));
}
```

**`execute_builtin.c`**

```c
#include "exec.h"

/**
 * ms_execute_builtin - Executes a built-in command.
 * @cmd: The command node containing arguments.
 * @shell: The shell state.
 *
 * Return: Status code of execution.
 */
int	ms_execute_builtin(t_cmd_node *cmd, t_shell *shell)
{
	if (ft_strcmp(cmd->argv[0], "cd") == 0)
		return (ms_builtin_cd(cmd, shell));
	else if (ft_strcmp(cmd->argv[0], "echo") == 0)
		return (ms_builtin_echo(cmd, shell));
	else if (ft_strcmp(cmd->argv[0], "pwd") == 0)
		return (ms_builtin_pwd(cmd, shell));
	else if (ft_strcmp(cmd->argv[0], "export") == 0)
		return (ms_builtin_export(cmd, shell));
	else if (ft_strcmp(cmd->argv[0], "unset") == 0)
		return (ms_builtin_unset(cmd, shell));
	else if (ft_strcmp(cmd->argv[0], "env") == 0)
		return (ms_builtin_env(cmd, shell));
	else if (ft_strcmp(cmd->argv[0], "exit") == 0)
		return (ms_builtin_exit(cmd, shell));
	else
	{
		ms_handle_error("Unknown built-in command");
		return (1);
	}
}

/**
 * Example implementation of the 'cd' built-in command.
 */
int	ms_builtin_cd(t_cmd_node *cmd, t_shell *shell)
{
	if (cmd->argc < 2)
	{
		ms_handle_error("cd: missing argument");
		return (1);
	}
	if (chdir(cmd->argv[1]) != 0)
	{
		perror("cd");
		return (1);
	}
	return (0);
}
```

### 4.2 External Commands

External commands are executed by spawning a new child process using `fork()` and replacing the child process image with the desired executable using `execve()`. The parent process waits for the child to complete using `waitpid()`.

#### 4.2.1 Implementation

1. **Fork a New Process:** Use `fork()` to create a child process.
2. **Child Process:**
   - Set up redirections if any.
   - Execute the external command using `execve()`.
3. **Parent Process:**
   - Wait for the child process to finish using `waitpid()`.
   - Retrieve and return the exit status.

#### 4.2.2 Code Example

**`execute_external.c`**

```c
#include "exec.h"

/**
 * ms_execute_external - Executes an external command.
 * @cmd: The command node containing arguments.
 * @shell: The shell state.
 *
 * Return: Status code of execution.
 */
int	ms_execute_external(t_cmd_node *cmd, t_shell *shell)
{
	pid_t	pid;
	int		status;

	pid = fork();
	if (pid < 0)
	{
		ms_handle_error("fork failed");
		return (1);
	}
	if (pid == 0)
	{
		/* Child Process */
		char	**envp = ms_get_envp(shell->env_data);
		if (execve(cmd->argv[0], cmd->argv, envp) == -1)
		{
			perror("execve");
			exit(EXIT_FAILURE);
		}
	}
	else
	{
		/* Parent Process */
		waitpid(pid, &status, 0);
		if (WIFEXITED(status))
			return (WEXITSTATUS(status));
		else
			return (1);
	}
}
```

---

## 5. Handling Redirections

Redirections allow users to redirect input and output streams of commands. Minishell supports the following redirections:

- `>`: Redirect standard output to a file (overwrite).
- `>>`: Redirect standard output to a file (append).
- `<`: Redirect standard input from a file.
- `<<`: Here-document (input redirection from a string).

### 5.1 Types of Redirections

| Operator | Description                                   |
|----------|-----------------------------------------------|
| `>`      | Redirects standard output to a file (overwrite). |
| `>>`     | Redirects standard output to a file (append).    |
| `<`      | Redirects standard input from a file.            |
| `<<`     | Here-document: redirects input from a string.    |

### 5.2 Implementation

1. **Identify Redirection Type:** Determine the type of redirection based on the AST node.
2. **Open Target File:** Use `open()` with appropriate flags and permissions.
3. **Duplicate File Descriptor:** Use `dup2()` to redirect the standard input/output to the target file.
4. **Close Unnecessary File Descriptors:** Ensure that file descriptors are properly closed after duplication.

### 5.3 Code Example

**`handle_redirections.c`**

```c
#include "exec.h"

/**
 * ms_handle_redirections - Handles input/output redirections.
 * @redir: The redirection node containing type and filename.
 * @shell: The shell state.
 *
 * Return: Status code (0 on success, 1 on failure).
 */
int	ms_handle_redirections(t_redirect_node *redir, t_shell *shell)
{
	int	fd;

	if (redir->type == NODE_REDIRECT_IN)
	{
		fd = open(redir->filename, O_RDONLY);
		if (fd < 0)
		{
			perror(redir->filename);
			return (1);
		}
		dup2(fd, STDIN_FILENO);
		close(fd);
	}
	else if (redir->type == NODE_REDIRECT_OUT)
	{
		fd = open(redir->filename, O_WRONLY | O_CREAT | O_TRUNC, 0644);
		if (fd < 0)
		{
			perror(redir->filename);
			return (1);
		}
		dup2(fd, STDOUT_FILENO);
		close(fd);
	}
	else if (redir->type == NODE_REDIRECT_APPEND)
	{
		fd = open(redir->filename, O_WRONLY | O_CREAT | O_APPEND, 0644);
		if (fd < 0)
		{
			perror(redir->filename);
			return (1);
		}
		dup2(fd, STDOUT_FILENO);
		close(fd);
	}
	else if (redir->type == NODE_REDIRECT_HEREDOC)
	{
		/* Implement here-document handling */
		// For simplicity, skipping implementation details
	}
	return (0);
}
```

---

## 6. Handling Pipelines

Pipelines allow the output of one command to be used as the input of another. This is achieved by connecting commands via pipes.

### 6.1 Pipeline Mechanism

- **Pipe Creation:** Use `pipe()` to create a unidirectional data channel.
- **Fork Processes:** For each command in the pipeline, fork a child process.
- **Redirect File Descriptors:**
  - **First Command:** Redirect standard output to the write end of the pipe.
  - **Middle Commands:** Redirect standard input from the read end and standard output to the next pipe's write end.
  - **Last Command:** Redirect standard input from the read end of the previous pipe.
- **Close Unused File Descriptors:** Ensure all unused file descriptors are closed to prevent resource leaks.
- **Wait for Processes:** Use `waitpid()` to wait for all child processes to finish.

### 6.2 Implementation

1. **Create Pipe:** Initialize a pipe using `pipe()`.
2. **Fork First Child:** Execute the left command, redirecting its output to the pipe.
3. **Fork Second Child:** Execute the right command, redirecting its input from the pipe.
4. **Close Pipe Ends:** In the parent process, close both ends of the pipe.
5. **Wait for Children:** Wait for both child processes to complete.

### 6.3 Code Example

**`execute_pipeline.c`**

```c
#include "exec.h"

/**
 * ms_execute_pipeline - Executes a pipeline of two commands.
 * @pipe_node: The pipeline node containing left and right AST nodes.
 * @shell: The shell state.
 *
 * Return: Status code of the last command in the pipeline.
 */
int	ms_execute_pipeline(t_pipe_node *pipe_node, t_shell *shell)
{
	int	pipefd[2];
	pid_t	pid1, pid2;
	int	status;

	if (pipe(pipefd) == -1)
	{
		ms_handle_error("pipe failed");
		return (1);
	}

	pid1 = fork();
	if (pid1 < 0)
	{
		ms_handle_error("fork failed");
		return (1);
	}
	if (pid1 == 0)
	{
		/* Child 1: Left Command */
		dup2(pipefd[1], STDOUT_FILENO); // Redirect stdout to pipe write end
		close(pipefd[0]); // Close unused read end
		close(pipefd[1]);
		ms_execute_ast(pipe_node->left, shell);
		exit(EXIT_FAILURE);
	}

	pid2 = fork();
	if (pid2 < 0)
	{
		ms_handle_error("fork failed");
		return (1);
	}
	if (pid2 == 0)
	{
		/* Child 2: Right Command */
		dup2(pipefd[0], STDIN_FILENO); // Redirect stdin to pipe read end
		close(pipefd[1]); // Close unused write end
		close(pipefd[0]);
		ms_execute_ast(pipe_node->right, shell);
		exit(EXIT_FAILURE);
	}

	/* Parent Process */
	close(pipefd[0]);
	close(pipefd[1]);
	waitpid(pid1, &status, 0);
	waitpid(pid2, &status, 0);
	return (WEXITSTATUS(status));
}
```

---

## 7. Logical Operators

Logical operators (`&&`, `||`) allow conditional execution of commands based on the success or failure of previous commands.

### 7.1 Types of Logical Operators

| Operator | Description                                         |
|----------|-----------------------------------------------------|
| `&&`     | Executes the next command only if the previous one succeeded (exit status `0`). |
| `||`     | Executes the next command only if the previous one failed (non-zero exit status). |

### 7.2 Implementation

1. **Execute Left Command:** Run the first command and capture its exit status.
2. **Determine Next Action:**
   - For `&&`: Execute the right command only if the left command succeeded.
   - For `||`: Execute the right command only if the left command failed.
3. **Return Status:** The exit status of the last executed command.

### 7.3 Code Example

**`execute_logical.c`**

```c
#include "exec.h"

/**
 * ms_execute_logical - Executes commands connected by logical operators.
 * @logic: The logical node containing left and right AST nodes.
 * @shell: The shell state.
 *
 * Return: Status code based on logical operator evaluation.
 */
int	ms_execute_logical(t_logic_node *logic, t_shell *shell)
{
	int	left_status;

	left_status = ms_execute_ast(logic->left, shell);
	if (logic->type == NODE_AND)
	{
		if (left_status == 0)
			return (ms_execute_ast(logic->right, shell));
		else
			return (left_status);
	}
	else if (logic->type == NODE_OR)
	{
		if (left_status != 0)
			return (ms_execute_ast(logic->right, shell));
		else
			return (left_status);
	}
	return (1);
}
```

---

## 8. Subshells

Subshells allow commands to be executed in a separate shell environment, isolating their execution context.

### 8.1 Subshell Mechanism

- **Execution Context:** Commands within a subshell are executed in a child process, ensuring that changes (like directory changes) do not affect the parent shell.
- **Syntax:** Typically denoted by parentheses `( command )`.

### 8.2 Implementation

1. **Fork a New Process:** Create a child process using `fork()`.
2. **Child Process:**
   - Execute the subshell AST.
   - Exit after execution.
3. **Parent Process:**
   - Wait for the child process to complete.
   - Retrieve and return the exit status.

### 8.3 Code Example

**`execute_subshell.c`**

```c
#include "exec.h"

/**
 * ms_execute_subshell - Executes commands within a subshell.
 * @subshell: The subshell node containing the child AST node.
 * @shell: The shell state.
 *
 * Return: Status code of the subshell execution.
 */
int	ms_execute_subshell(t_subshell_node *subshell, t_shell *shell)
{
	pid_t	pid;
	int		status;

	pid = fork();
	if (pid < 0)
	{
		ms_handle_error("fork failed");
		return (1);
	}
	if (pid == 0)
	{
		/* Child Process: Execute the subshell AST */
		ms_execute_ast(subshell->child, shell);
		exit(EXIT_FAILURE);
	}
	else
	{
		/* Parent Process */
		waitpid(pid, &status, 0);
		if (WIFEXITED(status))
			return (WEXITSTATUS(status));
		else
			return (1);
	}
}
```

---

## 9. Environment Variable Management

Environment variables are crucial for configuring the shell environment and are passed to external commands.

### 9.1 Environment Structure

The shell maintains environment variables using a linked list structure:

**`minishell.h`**

```c
typedef struct s_env
{
	char			*var;
	char			*value;
	struct s_env	*next;
}				t_env;

typedef struct s_env_data
{
	bool	env_exist;
	int		shell_lvl;
	t_env	*env;
	char	*path;
	char	*term;
	char	*shell;
}				t_env_data;

typedef struct s_shell
{
	t_env_data	*env_data;
	char		*user_input;
	int			error_code;
	t_gc		*gcl;
}				t_shell;
```

### 9.2 Implementation

1. **Convert Linked List to Array:** Before executing external commands, convert the linked list of environment variables to a null-terminated array of strings (`char **envp`).
2. **Pass to `execve()`:** Use the constructed `envp` array when calling `execve()`.

### 9.3 Code Example

**`environment.c`**

```c
#include "exec.h"

/**
 * ms_get_envp - Converts the environment linked list to an array.
 * @env_data: The environment data containing the linked list.
 *
 * Return: Null-terminated array of environment variables.
 */
char	**ms_get_envp(t_env_data *env_data)
{
	int		count = 0;
	t_env	*env = env_data->env;
	char	**envp;
	int		i = 0;

	/* Count the number of environment variables */
	while (env)
	{
		count++;
		env = env->next;
	}

	/* Allocate memory for envp */
	envp = gc_malloc(sizeof(char *) * (count + 1)); // Using libgc
	if (!envp)
	{
		ms_handle_error("Failed to allocate memory for envp");
		return (NULL);
	}

	/* Populate envp array */
	env = env_data->env;
	while (env)
	{
		envp[i++] = ft_strjoin(env->var, "=");
		envp[i - 1] = ft_strjoin(envp[i - 1], env->value);
		env = env->next;
	}
	envp[i] = NULL;
	return (envp);
}
```

---

## 10. Error Handling

Robust error handling ensures that the shell gracefully manages and reports errors encountered during execution.

### 10.1 Implementation

1. **Check Return Values:** After each critical operation (e.g., `fork()`, `execve()`, `open()`), check the return value for errors.
2. **Report Errors:** Use `perror()` or custom error messages to inform the user.
3. **Maintain Exit Status:** Update the shell's exit status based on the encountered errors.

### 10.2 Code Example

**`error_handling.c`**

```c
#include "exec.h"

/**
 * ms_handle_error - Handles and reports errors.
 * @msg: The error message to display.
 */
void	ms_handle_error(const char *msg)
{
	perror(msg);
}
```

---

## 11. Signal Handling

Proper signal handling ensures that the shell responds appropriately to user interrupts and system signals.

### 11.1 Implementation

1. **Initialize Signal Handlers:** Set up custom handlers for signals like `SIGINT` (`Ctrl-C`), `SIGQUIT` (`Ctrl-\`), etc.
2. **Restore Default Behavior in Child Processes:** Ensure that child processes have default signal behaviors to handle termination signals properly.
3. **Ignore Signals When Necessary:** Some signals may need to be ignored in specific contexts to prevent unintended behavior.

### 11.2 Code Example

**`signal_handling.c`**

```c
#include "exec.h"

/**
 * ms_init_std_signal - Initializes standard signal handlers.
 */
void	ms_init_std_signal(void)
{
	struct sigaction sa;

	sa.sa_handler = handle_sigint; // Custom handler for SIGINT
	sigemptyset(&sa.sa_mask);
	sa.sa_flags = SA_RESTART;
	sigaction(SIGINT, &sa, NULL);

	/* Ignore SIGQUIT */
	sa.sa_handler = SIG_IGN;
	sigaction(SIGQUIT, &sa, NULL);
}

/**
 * ms_stop_std_signal - Restores default signal handlers.
 */
void	ms_stop_std_signal(void)
{
	struct sigaction sa;

	sa.sa_handler = SIG_DFL;
	sigemptyset(&sa.sa_mask);
	sa.sa_flags = 0;
	sigaction(SIGINT, &sa, NULL);
	sigaction(SIGQUIT, &sa, NULL);
}

/**
 * handle_sigint - Custom handler for SIGINT.
 * @signum: Signal number.
 */
void	handle_sigint(int signum)
{
	(void)signum;
	ft_putchar_fd('\n', STDOUT_FILENO);
	rl_on_new_line();
	rl_replace_line("", 0);
	rl_redisplay();
}
```

---

## 12. Integration with Existing Modules

The execution module integrates seamlessly with existing modules like tokenization and AST parsing. Here's how the components interact:

1. **Tokenization:** User input is tokenized into a linked list of tokens.
2. **AST Parsing:** Tokens are parsed into an AST representing the command structure.
3. **Execution:** The AST is traversed and executed by the execution module.

**`main.c`**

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

## 13. Testing the Execution Module

Testing ensures that each component of the execution module functions as expected. The project utilizes the **Check** framework and **CTest** for unit testing.

### 13.1 Unit Tests

- **Built-in Commands:** Verify correct behavior of built-ins like `cd`, `echo`, etc.
- **External Commands:** Test execution of standard external commands like `ls`, `pwd`.
- **Redirections:** Ensure input/output redirections work as intended.
- **Pipelines:** Test pipelines connecting multiple commands.
- **Logical Operators:** Verify conditional execution using `&&` and `||`.
- **Subshells:** Test execution within subshells.

### 13.2 Example Test Case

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
