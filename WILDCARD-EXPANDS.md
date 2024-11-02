## **Handling Wildcards (`*`) and Variable Expansions (`$VAR`)**

### **Overview**

- **Wildcard Expansion (Globbing)**:
  - Wildcards allow users to specify patterns that match multiple filenames or paths.
  - Common wildcards:
    - `*`: Matches any number of characters (including zero).
    - `?`: Matches any single character.
    - `[abc]`: Matches any one character in the brackets.
    - `[a-z]`: Matches any one character in the specified range.

- **Variable Expansion**:
  - Variables are placeholders that the shell replaces with their values.
  - Denoted by a `$` prefix, such as `$HOME`, `$PATH`, or `$USER`.

### **When to Perform Expansions**

- **Variable Expansion** should occur **before** wildcard expansion.
  - This allows variables that contain wildcard characters to be expanded correctly.
- **Wildcard Expansion** happens after variable expansion, transforming patterns into matching filenames.

---

## **Implementing Variable Expansion**

### **1. Update the Tokenizer**

Before handling expansions, ensure your tokenizer can:

- **Identify Tokens**: Split the input into tokens, respecting quotes and escape characters.
- **Handle Quotes**:
  - **Single Quotes `'...'`**: Preserve the text exactly; no expansions occur.
  - **Double Quotes `"..."`**: Allow variable expansion but prevent wildcard expansion.

### **2. Implement Variable Expansion Function**

**Function Prototype**:

```c
char *ms_expand_variables(const char *token, t_env_data *env_data);
```

**Implementation**:

```c
#include "../../include/exec.h"
#include "../../include/minishell.h"
#include <ctype.h>

char *ms_expand_variables(const char *token, t_env_data *env_data)
{
    char *result = ft_strdup("");
    size_t i = 0;

    while (token[i])
    {
        if (token[i] == '$')
        {
            i++;
            if (token[i] == '\0')
            {
                // Handle '$' at the end of the token
                result = ft_strjoin_free(result, ft_strdup("$"));
                break;
            }
            else if (token[i] == '?')
            {
                // Special variable '$?'
                char *exit_status = ft_itoa(env_data->last_exit_status);
                result = ft_strjoin_free(result, exit_status);
                i++;
            }
            else if (token[i] == '{')
            {
                // Handle '${VAR_NAME}'
                size_t start = ++i;
                while (token[i] && token[i] != '}')
                    i++;
                if (token[i] == '}')
                {
                    char *var_name = ft_substr(token, start, i - start);
                    char *var_value = ms_getenv(var_name, env_data);
                    result = ft_strjoin_free(result, ft_strdup(var_value ? var_value : ""));
                    free(var_name);
                    i++;
                }
                else
                {
                    // Handle error: unmatched '{'
                    ms_handle_error("Minishell: unmatched '{'\n");
                    free(result);
                    return NULL;
                }
            }
            else
            {
                // Handle '$VAR_NAME'
                size_t start = i;
                while (token[i] && (isalnum(token[i]) || token[i] == '_'))
                    i++;
                char *var_name = ft_substr(token, start, i - start);
                char *var_value = ms_getenv(var_name, env_data);
                result = ft_strjoin_free(result, ft_strdup(var_value ? var_value : ""));
                free(var_name);
            }
        }
        else
        {
            // Regular character
            size_t start = i;
            while (token[i] && token[i] != '$')
                i++;
            char *text = ft_substr(token, start, i - start);
            result = ft_strjoin_free(result, text);
        }
    }
    return result;
}
```

**Notes**:

- **`ft_strjoin_free`**: A helper function that joins two strings and frees the first string.
- **Handling Special Cases**:
  - `$?`: Represents the exit status of the last command.
  - `${VAR}`: Allows variable names enclosed in braces.
- **Error Handling**:
  - Unmatched braces or invalid variable names should be handled gracefully.

### **3. Integrate Variable Expansion**

- In your parsing phase, for each token that is not enclosed in single quotes, perform variable expansion:

  ```c
  char *expanded_token = ms_expand_variables(token, shell->env_data);
  if (!expanded_token)
  {
      // Handle error
      return -1;
  }
  // Replace the original token with the expanded token
  ```

- Ensure that tokens inside single quotes `'...'` are left untouched.

---

## **Implementing Wildcard Expansion (Globbing)**

### **1. Identify Tokens with Wildcards**

- After variable expansion, check tokens for wildcard characters (`*`, `?`, `[`, `]`).
- Wildcard expansion should not occur within double quotes in most shells.

### **2. Use `glob()` Function**

- The `glob()` function from the standard C library can perform filename pattern matching.

**Example**:

```c
#include <glob.h>

char **ms_expand_wildcards(const char *pattern)
{
    glob_t glob_results;
    int ret = glob(pattern, GLOB_NOCHECK, NULL, &glob_results);
    if (ret != 0)
    {
        // Handle glob error
        return NULL;
    }

    // Copy glob results into a NULL-terminated array of strings
    char **matches = malloc(sizeof(char *) * (glob_results.gl_pathc + 1));
    if (!matches)
    {
        globfree(&glob_results);
        return NULL;
    }

    for (size_t i = 0; i < glob_results.gl_pathc; i++)
    {
        matches[i] = ft_strdup(glob_results.gl_pathv[i]);
    }
    matches[glob_results.gl_pathc] = NULL;

    globfree(&glob_results);
    return matches;
}
```

### **3. Integrate Wildcard Expansion**

- For each token identified to contain wildcards:

  ```c
  char **expanded_tokens = ms_expand_wildcards(token);
  if (!expanded_tokens)
  {
      // Handle error
      return -1;
  }
  // Replace the token in the argv array with the expanded tokens
  ```

- Adjust your command's `argv` array to include all the expanded tokens.

### **4. Updating Command Structures**

- Since wildcard expansion can result in multiple tokens, ensure that your command structures can handle dynamic arrays of arguments.

### **5. Considerations**

- **Order of Expansion**:
  - Perform variable expansion before wildcard expansion.
- **Quoting**:
  - Tokens inside double quotes:
    - Variable expansion occurs.
    - Wildcard expansion does not occur.
  - Tokens inside single quotes:
    - Neither variable nor wildcard expansion occurs.
- **Escaping**:
  - Use backslash `\` to escape special characters.
  - For example, `\*` represents a literal `*` character.

---

## **Examples**

### **1. Variable Expansion**

**Command**:

```bash
echo "Home directory: $HOME"
```

**Processing Steps**:

- **Tokenization**: `["echo", "\"Home directory: $HOME\""]`
- **Variable Expansion**:
  - Token: `"Home directory: $HOME"`
  - Expanded Token: `"Home directory: /home/username"`
- **Result**: The `echo` command receives the expanded string.

### **2. Wildcard Expansion**

**Command**:

```bash
ls *.c
```

**Processing Steps**:

- **Tokenization**: `["ls", "*.c"]`
- **Variable Expansion**: None needed.
- **Wildcard Expansion**:
  - Token: `"*.c"`
  - Expanded Tokens: `["main.c", "utils.c", "mshell.c"]` (assuming these files exist)
- **Result**: The `ls` command receives all `.c` files as arguments.

### **3. Combined Expansion**

**Command**:

```bash
echo $FILES
```

Assuming `FILES="*.txt"`

**Processing Steps**:

- **Variable Expansion**:
  - Token: `"$FILES"`
  - Expanded Token: `"*.txt"`
- **Wildcard Expansion**:
  - Token: `"*.txt"`
  - Expanded Tokens: `["file1.txt", "file2.txt"]` (assuming these files exist)
- **Result**: The `echo` command receives the list of `.txt` files.

### **4. Quoting Behavior**

**Command**:

```bash
echo "$FILES"
```

Assuming `FILES="*.txt"`

**Processing Steps**:

- **Tokenization**: `["echo", "\"$FILES\""]`
- **Variable Expansion**:
  - Token: `"$FILES"`
  - Expanded Token: `"*.txt"`
- **Wildcard Expansion**:
  - No wildcard expansion occurs inside double quotes.
- **Result**: The `echo` command outputs `*.txt`.

---

## **Implementing in Your Shell**

### **1. Update Parsing Logic**

- Modify your parser to handle expansions in the correct order.
- Ensure that tokens are processed for variable expansion unless they are inside single quotes.
- After variable expansion, process tokens for wildcard expansion unless they are inside double quotes or escaped.

### **2. Handle Quoting and Escaping**

- Your tokenizer should recognize and properly handle:
  - Single quotes `'...'` and double quotes `"..."`.
  - Escape characters `\`.

### **3. Adjust Execution Context**

- Ensure that the `argv` arrays in your command structures can be dynamically adjusted to include expanded tokens.

### **4. Error Handling**

- **Undefined Variables**:
  - Decide whether to replace undefined variables with an empty string or leave them unchanged.
- **No Matches for Wildcards**:
  - Decide whether to pass the pattern as-is or report an error.

### **5. Testing**

- Test various scenarios to ensure that expansions occur correctly:

  - Variables containing spaces.
  - Nested variable expansions.
  - Wildcards matching zero, one, or multiple files.
  - Combinations of quotes and escapes.

---

## **Additional Considerations**

### **Memory Management**

- Ensure that dynamically allocated memory (e.g., for expanded tokens) is properly freed after use to prevent memory leaks.

### **Performance**

- Be mindful of the performance impact when handling large numbers of files with wildcards.
- Consider limiting the number of files matched or optimizing the expansion functions.

### **Security**

- Be cautious when expanding variables and wildcards, especially if your shell will be exposed to untrusted input.
- Avoid code injection vulnerabilities by sanitizing inputs where necessary.

---