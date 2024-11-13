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

### **1. Verify `.gitmodules` Configuration**

First, ensure that your `.gitmodules` file is correctly configured. Based on your input, it should look like this:

```ini
[submodule "lib/libft"]
  path = lib/libft
  url = https://github.com/jeportie/libft.git

[submodule "lib/libgc"]
  path = lib/libgc
  url = https://github.com/jeportie/libgc.git
```

### **2. Check Git Configuration for Submodules**

Ensure that Git recognizes these submodules by checking your repository's configuration.

```bash
cat .git/config
```

You should see entries similar to the following:

```ini
[submodule "lib/libft"]
  url = https://github.com/jeportie/libft.git

[submodule "lib/libgc"]
  url = https://github.com/jeportie/libgc.git
```

If these entries are missing, Git isn't aware of the submodules despite their presence in `.gitmodules`. This typically happens if submodules were added manually without using Git commands.

### **3. Re-Add Submodules Properly**

To ensure that Git correctly tracks and initializes the submodules, it's best to re-add them using Git commands. This will update both `.gitmodules` and the repository's index appropriately.

**a. Remove Existing Submodule Entries**

First, remove any existing submodule configurations to avoid conflicts.

```bash
git submodule deinit -f lib/libft lib/libgc
git rm -f lib/libft lib/libgc
rm -rf .git/modules/lib/libft .git/modules/lib/libgc
rm -rf lib
```

**b. Re-Add the Submodules**

Now, add the submodules again using `git submodule add`. This ensures that Git properly tracks them.

```bash
git submodule add https://github.com/jeportie/libft.git lib/libft
git submodule add https://github.com/jeportie/libgc.git lib/libgc
```

**c. Commit the Changes**

After adding the submodules, commit the changes to your repository.

```bash
git commit -m "Add libft and libgc as submodules"
```

### **4. Initialize and Update Submodules**

Now, initialize and update the submodules to clone their repositories into the `lib` directory.

```bash
git submodule update --init --recursive
```

### **5. Verify Submodules Are Cloned**

Check the contents of the `lib` directory to ensure that the submodules have been cloned correctly.

```bash
ls lib
```

You should see:

```
libft  libgc
```

### **6. Check Submodule Status**

Verify that the submodules are correctly checked out to the desired commit.

```bash
git submodule status
```

Expected output:

```
e1a2b3c4d5 lib/libft (heads/main)
f6g7h8i9j0 lib/libgc (heads/main)
```

*Note: The commit hashes and branch names may vary.*

### **7. Common Issues and Solutions**

If you still encounter issues after following the above steps, consider the following potential problems and their solutions:

#### **a. Incorrect Submodule URLs**

Ensure that the URLs in `.gitmodules` are correct and accessible. You can test by trying to clone them manually.

```bash
git clone https://github.com/jeportie/libft.git
git clone https://github.com/jeportie/libgc.git
```

If cloning fails, verify that the repositories exist and that you have the necessary permissions to access them.

#### **b. Network or Permission Issues**

Ensure that your network connection is stable and that there are no firewall or proxy settings blocking Git operations. If the repositories are private, ensure you have the correct access rights and that your Git credentials are properly configured.

#### **c. Git Version**

Ensure you're using a Git version that supports submodules properly. Git 2.x or later is recommended.

```bash
git --version
```

If you're using an outdated version, consider updating Git.

#### **d. Detached HEAD in Submodules**

Sometimes, submodules can be in a detached HEAD state. To attach them to a specific branch:

```bash
cd lib/libft
git checkout main
cd ../../lib/libgc
git checkout main
cd ../../
```

Replace `main` with the appropriate branch name if different.

### **8. Cloning the Repository with Submodules**

For future reference, when cloning repositories with submodules, it's efficient to use the `--recursive` flag to automatically initialize and update all submodules.

```bash
git clone --recursive https://github.com/yourusername/Minishell.git
```

If you've already cloned the repository without this flag, you can initialize and update submodules as follows:

```bash
git submodule update --init --recursive
```

### **9. Final Verification**

After performing all the above steps, perform a final verification:

1. **List Submodules:**

   ```bash
   git submodule
   ```

   Expected output:

   ```
   1234567 lib/libft (v1.0.0)
   89abcde lib/libgc (v2.0.0)
   ```

2. **Check Directory Contents:**

   ```bash
   ls lib
   ```

   Expected output:

   ```
   libft  libgc
   ```

3. **Navigate into Submodules:**

   ```bash
   cd lib/libft
   git status
   ```

   Ensure you're on the correct branch and that the repository is clean.

### **10. If Problems Persist**

If after all these steps your submodules are still not being cloned or initialized correctly, please provide the following information for further assistance:

- **Output of `git submodule status`**
- **Contents of `.git/config`**
- **Any error messages received during `git submodule update --init --recursive`**
- **Git version (`git --version`)**
- **Permissions and accessibility of the submodule repositories**

This information will help in diagnosing the issue more precisely.

---
To set up SSH for your Git remote, you’ll need to generate an SSH key (if you don’t already have one), add it to your GitHub account, and then change the remote URL to use SSH instead of HTTPS. Here’s how:

1. **Generate an SSH Key (if not already generated)**:
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
   - When prompted, save it to the default location by pressing Enter.
   - This will generate two files: `~/.ssh/id_ed25519` (your private key) and `~/.ssh/id_ed25519.pub` (your public key).

2. **Add Your SSH Key to the SSH Agent**:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. **Copy Your SSH Public Key**:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
   - Copy the output, which starts with `ssh-ed25519`.

4. **Add the SSH Key to Your GitHub Account**:
   - Go to [GitHub SSH keys settings](https://github.com/settings/keys).
   - Click **New SSH Key**, paste the key, and give it a title.

5. **Change Your Git Remote to Use SSH**:
   In your repository, update the remote URL to SSH:
   ```bash
   git remote set-url origin git@github.com:jeportie/VisuTest.git
   ```

6. **Test the SSH Connection**:
   ```bash
   ssh -T git@github.com
   ```
   - You should see a success message if everything is set up correctly.
