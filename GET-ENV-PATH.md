

## **Implementation Using the `gc` Library**

### **1. Overview**

We'll adjust the implementation to:

- Use `gc_register`, `gc_nest_register`, `gc_cleanup`, etc., for memory management.
- Ensure consistency with your existing codebase and memory management practices.
- Adapt the code to your Minishell structures and conventions.

---

### **2. Implementing `ms_getenv` with `gc`**

```c
#include "../../include/minishell.h"
#include "../../include/libgc.h"

char *ms_getenv(const char *name, t_env_data *env_data)
{
    t_env *current;
    size_t name_len;

    if (!name || !env_data || !env_data->env)
        return NULL;

    current = env_data->env;
    name_len = ft_strlen(name);

    while (current)
    {
        if (ft_strncmp(current->var, name, name_len) == 0 && current->var[name_len] == '\0')
            return current->value;
        current = current->next;
    }
    return NULL; // Variable not found
}
```

**Note:**

- Since `ms_getenv` returns a pointer to an existing string in your environment list, we don't need to manage memory here.
- No `gc` functions are needed in this function.

---

### **3. Implementing `ms_resolve_command_path` with `gc`**

We'll adjust the implementation to use `gc_register`, `gc_nest_register`, and other `gc` functions for memory management.

#### **3.1. Implementing `ms_concat_path`**

```c
static char *ms_concat_path(const char *path, const char *command)
{
    char *cmd_path;
    char *tmp;

    tmp = ft_strjoin(path, "/");
    if (!tmp)
    {
        perror("minishell: memory allocation error");
        return NULL;
    }
    gc_register(tmp);

    cmd_path = ft_strjoin(tmp, command);
    if (!cmd_path)
    {
        perror("minishell: memory allocation error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    gc_register(cmd_path);

    // Since tmp is no longer needed, we can unlock and collect it
    gc_unlock(tmp);
    gc_collect();

    return cmd_path;
}
```

**Explanation:**

- **Memory Management with `gc`:**
  - Use `gc_register` to register allocated memory with the garbage collector.
  - When `tmp` is no longer needed, unlock and collect it using `gc_unlock` and `gc_collect`.

---

#### **3.2. Implementing `ms_resolve_command_path`**

```c
#include "../../include/exec.h"
#include "../../include/minishell.h"
#include "../../include/libgc.h"
#include <unistd.h>
#include <stdlib.h>
#include <stdio.h>

char *ms_resolve_command_path(const char *command, t_shell *shell)
{
    char *path_env;
    char **paths;
    char *cmd_path;
    int i;

    // If the command contains a slash, treat it as a path
    if (ft_strchr(command, '/'))
    {
        if (access(command, X_OK) == 0)
            return ft_strdup_gc(command); // Use ft_strdup_gc which registers with gc
        else
            return NULL; // Command not found or not executable
    }

    // Get PATH environment variable
    path_env = ms_getenv("PATH", shell->env_data);
    if (!path_env)
        return NULL; // PATH not set

    // Split PATH into directories
    paths = ft_split(path_env, ':');
    if (!paths)
    {
        perror("minishell: memory allocation error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    gc_nest_register(paths); // Register the array with gc
    gc_nest_lock(paths);

    // Search for the command in each directory
    i = 0;
    cmd_path = NULL;
    while (paths[i])
    {
        cmd_path = ms_concat_path(paths[i], command);
        if (!cmd_path)
        {
            gc_cleanup();
            exit(EXIT_FAILURE);
        }
        if (access(cmd_path, X_OK) == 0)
        {
            gc_nest_unlock(paths);
            gc_nest_collect();
            return cmd_path; // Command found
        }
        gc_unlock(cmd_path);
        gc_collect();
        cmd_path = NULL;
        i++;
    }

    // Command not found
    gc_nest_unlock(paths);
    gc_nest_collect();
    return NULL;
}
```

**Explanation:**

- **Using `gc_nest_register` and `gc_nest_lock`:**
  - Register the array of strings (`paths`) with the garbage collector.
  - Lock it to prevent premature collection.
- **Unlocking and Collecting:**
  - When the array or a string is no longer needed, unlock and collect it using `gc_nest_unlock` and `gc_nest_collect` or `gc_unlock` and `gc_collect`.
- **Error Handling:**
  - If memory allocation fails, use `gc_cleanup` to free all registered memory before exiting.
- **Returning the Command Path:**
  - When returning `cmd_path`, ensure it's still registered with `gc` to be managed appropriately.

---

#### **3.3. Adjusting `ft_strdup` and `ft_strjoin` Functions**

Since you use `gc` for memory management, you might have versions of `ft_strdup` and `ft_strjoin` that automatically register allocated memory with the garbage collector.

For example:

```c
char *ft_strdup_gc(const char *s1)
{
    char *copy = ft_strdup(s1);
    if (!copy)
    {
        perror("minishell: memory allocation error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    gc_register(copy);
    return copy;
}

char *ft_strjoin_gc(const char *s1, const char *s2)
{
    char *joined = ft_strjoin(s1, s2);
    if (!joined)
    {
        perror("minishell: memory allocation error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    gc_register(joined);
    return joined;
}
```

- Alternatively, you can modify `ft_strdup` and `ft_strjoin` to always register with `gc`.

---

### **4. Adjusting `ms_execute_external`**

```c
int ms_execute_external(t_cmd_node *cmd_node, t_exec_context *context)
{
    pid_t pid;
    char *cmd_path;
    int status;

    // Resolve command path
    cmd_path = ms_resolve_command_path(cmd_node->argv[0], context->shell);
    if (cmd_path == NULL)
    {
        ft_putstr_fd("minishell: command not found: ", STDERR_FILENO);
        ft_putendl_fd(cmd_node->argv[0], STDERR_FILENO);
        return 127;
    }

    // Fork a child process
    pid = fork();
    if (pid == -1)
    {
        perror("minishell: fork error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    else if (pid == 0)
    {
        // Child process
        ms_child_process(cmd_node, context, cmd_path);
    }
    else
    {
        // Parent process
        ms_parent_process(pid, context);
    }

    // Unlock and collect cmd_path
    gc_unlock(cmd_path);
    gc_collect();

    return context->exit_status;
}
```

**Explanation:**

- **Memory Management:**
  - `cmd_path` is registered with `gc` within `ms_resolve_command_path`.
  - After using `cmd_path`, unlock and collect it using `gc_unlock` and `gc_collect`.

---

### **5. Adjusting `ms_child_process`**

```c
static void ms_child_process(t_cmd_node *cmd_node, t_exec_context *context, char *cmd_path)
{
    // Set up redirections
    if (context->stdin_fd != STDIN_FILENO)
        ms_redirect_input(context->stdin_fd);

    if (context->stdout_fd != STDOUT_FILENO)
        ms_redirect_output(context->stdout_fd);

    // Generate envp
    char **envp = ms_get_envp(context->shell->env_data);
    if (!envp)
    {
        perror("minishell: memory allocation error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    gc_nest_register(envp);
    gc_nest_lock(envp);

    // Execute the command
    execve(cmd_path, cmd_node->argv, envp);

    // If execve returns, an error occurred
    perror("minishell: execve error");
    gc_cleanup();
    exit(EXIT_FAILURE);
}
```

**Explanation:**

- **Generating `envp`:**
  - Use `gc_nest_register` and `gc_nest_lock` for the environment array.
- **Cleaning Up on Error:**
  - If an error occurs, call `gc_cleanup` to free all registered memory before exiting.

---

### **6. Implementing `ms_get_envp` with `gc`**

```c
char **ms_get_envp(t_env_data *env_data)
{
    t_env *env = env_data->env;
    int count = 0;
    char **envp;
    int i;

    // Count the number of environment variables
    for (t_env *tmp = env; tmp; tmp = tmp->next)
        count++;

    // Allocate memory for the array
    envp = (char **)malloc(sizeof(char *) * (count + 1));
    if (!envp)
        return NULL; // Memory allocation failed
    gc_nest_register(envp);
    gc_nest_lock(envp);

    // Populate the array
    i = 0;
    for (t_env *tmp = env; tmp; tmp = tmp->next, i++)
    {
        envp[i] = ft_strjoin_three_gc(tmp->var, "=", tmp->value);
        if (!envp[i])
        {
            gc_cleanup();
            exit(EXIT_FAILURE);
        }
        gc_register(envp[i]);
    }
    envp[i] = NULL; // Null-terminate the array
    return envp;
}
```

**Explanation:**

- **Using `gc_nest_register` and `gc_nest_lock`:**
  - Register the array `envp` with the garbage collector.
- **Registering Individual Strings:**
  - Each string in `envp` is registered with `gc_register`.
- **Error Handling:**
  - If memory allocation fails, call `gc_cleanup` and exit.

---

### **7. Adjusting Supporting Functions**

#### **7.1. `ft_strjoin_three_gc`**

Implement a function to concatenate three strings and register the result with `gc`.

```c
char *ft_strjoin_three_gc(const char *s1, const char *s2, const char *s3)
{
    char *tmp;
    char *result;

    tmp = ft_strjoin_gc(s1, s2);
    if (!tmp)
    {
        gc_cleanup();
        exit(EXIT_FAILURE);
    }

    result = ft_strjoin_gc(tmp, s3);
    gc_unlock(tmp);
    gc_collect();
    if (!result)
    {
        gc_cleanup();
        exit(EXIT_FAILURE);
    }

    return result;
}
```

---

### **8. Adjusting `ms_handle_redirections`**

Ensure that any file descriptors opened are registered and closed appropriately.

```c
int ms_handle_redirections(t_ast_node *node, t_exec_context *context)
{
    int fd;

    if (node->type == NODE_REDIRECT_IN)
    {
        t_redirect_node *redir = &node->data.redirect;
        fd = open(redir->filename, O_RDONLY);
        if (fd == -1)
        {
            perror("minishell: open error (input redirection)");
            return -1;
        }
        gc_fd_register(fd); // Register file descriptor with gc
        context->stdin_fd = fd;
        return ms_handle_redirections(redir->child, context);
    }
    else if (node->type == NODE_REDIRECT_OUT)
    {
        t_redirect_node *redir = &node->data.redirect;
        fd = open(redir->filename, O_WRONLY | O_CREAT | O_TRUNC, 0644);
        if (fd == -1)
        {
            perror("minishell: open error (output redirection)");
            return -1;
        }
        gc_fd_register(fd);
        context->stdout_fd = fd;
        return ms_handle_redirections(redir->child, context);
    }
    else if (node->type == NODE_REDIRECT_APPEND)
    {
        t_redirect_node *redir = &node->data.redirect;
        fd = open(redir->filename, O_WRONLY | O_CREAT | O_APPEND, 0644);
        if (fd == -1)
        {
            perror("minishell: open error (append redirection)");
            return -1;
        }
        gc_fd_register(fd);
        context->stdout_fd = fd;
        return ms_handle_redirections(redir->child, context);
    }
    else if (node->type == NODE_REDIRECT_HEREDOC)
    {
        // Handle here-document logic
        // Assume we have a function ms_handle_heredoc that returns fd
        fd = ms_handle_heredoc(node, context);
        if (fd == -1)
        {
            perror("minishell: heredoc error");
            return -1;
        }
        gc_fd_register(fd);
        context->stdin_fd = fd;
        return ms_handle_redirections((&node->data.redirect)->child, context);
    }
    else
    {
        // No more redirections, return success
        return 0;
    }
}
```

**Explanation:**

- **Registering File Descriptors:**
  - Use `gc_fd_register(fd)` to register file descriptors with the garbage collector.
- **Closing File Descriptors:**
  - The garbage collector will close registered file descriptors upon cleanup.

---

### **9. Adjusting `ms_execute_pipeline`**

Ensure that pipes are registered with `gc` and file descriptors are managed properly.

```c
int ms_execute_pipeline(t_pipe_node *pipe_node, t_exec_context *context)
{
    int pipefd[2];
    pid_t pid1, pid2;
    int status;

    // Create a pipe
    if (pipe(pipefd) == -1)
    {
        perror("minishell: pipe error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    gc_fd_register(pipefd[0]);
    gc_fd_register(pipefd[1]);

    // Fork the first child process (left command)
    pid1 = fork();
    if (pid1 == -1)
    {
        perror("minishell: fork error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    else if (pid1 == 0)
    {
        // Child process: Left command
        close(pipefd[0]); // Close unused read end
        gc_fd_unregister(pipefd[0]); // Unregister since it's closed
        if (dup2(pipefd[1], STDOUT_FILENO) == -1)
        {
            perror("minishell: dup2 error (pipe write)");
            gc_cleanup();
            exit(EXIT_FAILURE);
        }
        close(pipefd[1]);
        gc_fd_unregister(pipefd[1]);

        // Execute the left command
        ms_execute_ast(pipe_node->left, context->shell);
        gc_cleanup();
        exit(context->exit_status);
    }

    // Fork the second child process (right command)
    pid2 = fork();
    if (pid2 == -1)
    {
        perror("minishell: fork error");
        gc_cleanup();
        exit(EXIT_FAILURE);
    }
    else if (pid2 == 0)
    {
        // Child process: Right command
        close(pipefd[1]); // Close unused write end
        gc_fd_unregister(pipefd[1]);
        if (dup2(pipefd[0], STDIN_FILENO) == -1)
        {
            perror("minishell: dup2 error (pipe read)");
            gc_cleanup();
            exit(EXIT_FAILURE);
        }
        close(pipefd[0]);
        gc_fd_unregister(pipefd[0]);

        // Execute the right command
        ms_execute_ast(pipe_node->right, context->shell);
        gc_cleanup();
        exit(context->exit_status);
    }

    // Parent process
    close(pipefd[0]);
    close(pipefd[1]);
    gc_fd_unregister(pipefd[0]);
    gc_fd_unregister(pipefd[1]);

    // Wait for both child processes
    waitpid(pid1, &status, 0);
    waitpid(pid2, &status, 0);

    // Update exit status
    if (WIFEXITED(status))
        context->exit_status = WEXITSTATUS(status);
    else if (WIFSIGNALED(status))
        context->exit_status = 128 + WTERMSIG(status);
    else
        context->exit_status = -1;

    return context->exit_status;
}
```

**Explanation:**

- **Registering Pipe File Descriptors:**
  - Use `gc_fd_register` to register `pipefd[0]` and `pipefd[1]`.
- **Unregistering After Closing:**
  - After closing a file descriptor, unregister it using `gc_fd_unregister`.
- **Memory Management in Child Processes:**
  - Call `gc_cleanup` before exiting child processes to clean up allocated resources.

---

### **10. Testing the Implementation**

- **Test Commands with Memory Allocations:**
  - Ensure that commands requiring memory allocations are handled correctly.
- **Test Redirections and Pipelines:**
  - Verify that file descriptors are managed properly.
- **Monitor for Memory Leaks:**
  - Use tools like Valgrind to check for memory leaks, even when using `gc`.
- **Test Edge Cases:**
  - Commands that do not exist.
  - Commands with incorrect permissions.
  - Commands with long arguments.

---

### **11. Additional Notes**

- **Consistency with Garbage Collector Usage:**
  - Ensure that all dynamically allocated memory is registered with `gc`.
  - Be consistent with locking and unlocking resources to prevent premature collection.
- **Error Handling:**
  - Use `gc_cleanup` when exiting due to errors to ensure all resources are freed.
- **Signal Handling:**
  - Be cautious with signals that might interrupt your program and ensure `gc` can clean up appropriately.

---
