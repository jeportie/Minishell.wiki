## 1. Maintenance Manual

### Commands and Processes

#### 1.1. Working with Branches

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

#### 1.2. Code Reviews

- **Reviewing a Pull Request:**

  - Both pair programmers should review the code.
  - Use GitHub's review tools to comment on code and approve changes.

#### 1.3. Running Tests Locally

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

#### 1.4. Dealing with Merge Conflicts

- **Pull Latest Changes Before Pushing:**

  ```bash
  git pull origin develop
  ```

- **Resolving Conflicts:**

  - Open conflicting files.
  - Look for conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
  - Choose the correct code and remove conflict markers.
  - Add and commit the resolved files.

#### 1.5. Maintaining Submodules

- **Initializing Submodules:**

  ```bash
  git submodule update --init --recursive
  ```

- **Updating Submodules:**

  ```bash
  git submodule update --remote --merge
  ```

#### 1.6. Updating the README To-Do List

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