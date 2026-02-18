~~~
# Summary of All Issues Fixed

## 1. **Missing `arrayIndex++` in Redirection Functions (CRITICAL)**
**Problem:** Infinite loop - the while loop never advances through the array.

**Fix:** Add `arrayIndex++` in the else block:
```c
} else {
    arg1[argIndex] = beforePipeCommandArray[arrayIndex];
    argIndex++;
    arrayIndex++;  // ✅ ADD THIS!
}
```
Apply to both `redirectionPipesWriterProcess` and `redirectionPipesReaderProcess`.

---

## 2. **Only Waiting for ONE Child (You Have TWO!)**
**Problem:** Parent only waits once, but has two children. Second child becomes zombie or gets killed prematurely.

**Fix:** Wait for both children:
```c
// Wait for BOTH children
for (int i = 0; i < 2; i++) {
    if (wait(&status) == -1) {
        perror("Error in child process termination.");
        // error handling
    }
}
```

---

## 3. **`return` Instead of `exit()` in Error Handlers**
**Problem:** When redirection fails in a child process, `return` doesn't exit the child - it continues to `execvp` with broken file descriptors.

**Fix:** Change all `return` to `exit(EXIT_FAILURE)` in:
- `redirectionSTDOUTtoFile()`
- `redirectionSTDINtoFile()`

```c
if (new_stdout == -1){
    perror("error when opening file");
    exit(EXIT_FAILURE);  // ✅ Not return!
}
```

---

## 4. **Missing Error Handling After `execvp()`**
**Problem:** If `execvp()` fails, child process continues running instead of exiting.

**Fix:** Add after both `execvp()` calls:
```c
execvp(arg1[0], arg1);
perror("execvp failed");
exit(EXIT_FAILURE);  // ✅ ADD THIS!
```

---

## 5. **Parent Closes Pipes Before Forking Second Child**
**Problem:** If parent closes pipes between the two forks, second child might not inherit open file descriptors properly, causing lost output.

**Fix:** Fork both children FIRST, then close pipes in parent:
```c
childPid1 = fork();
if (childPid1 == 0) { /* child1 code */ }

childPid2 = fork();  // Fork second child
if (childPid2 == 0) { /* child2 code */ }

// ✅ Close pipes ONLY AFTER both children are forked
close(fd[0]);
close(fd[1]);

// Then wait for both
for (int i = 0; i < 2; i++) {
    wait(&status);
}
```

---

These 5 fixes should resolve all your pipe issues!

# Summary of All Issues

## **1. Linker Error (Original Compilation Problem)**
- **Problem:** Function name typo: `redirectionSTDOuttoFile` vs `redirectionSTDOUTtoFile`
- **Fix:** Changed function name to `redirectionSTDOUTtoFile` (consistent capitalization)

## **2. Missing Return Statements (Warnings)**
- **Problem:** Functions at lines 235 and 259 don't return values in all code paths
- **Location:** `handleRedirectionIn()` and `handleRedirectionOut()`
- **Fix:** Both functions now explicitly return `1` at the end

## **3. Pipe Hanging Issue - Parent Not Closing Pipe FDs**
- **Problem:** Parent process never closes `fd[0]` and `fd[1]` after forking
- **Effect:** Child2 (reader) never receives EOF because parent still holds write end open
- **Fix:** Parent must close both `close(fd[0])` and `close(fd[1])` before waiting

## **4. Wrong Function Called in Child2**
- **Problem:** Child2 calls `redirectionPipesWriterProcess(beforePipeCommandArray)` 
- **Should be:** `redirectionPipesReaderProcess(afterPipeCommandArray)`
- **Effect:** Child2 processes wrong commands and wrong array

## **5. File Descriptors Not Closed After dup2()**
- **Problem:** After `dup2(fd[1], STDOUT_FILENO)` and `dup2(fd[0], STDIN_FILENO)`, original FDs not closed
- **Fix:** Add `close(fd[1])` in Child1 and `close(fd[0])` in Child2 after their respective `dup2()` calls

## **6. Double Fork Bug**
- **Problem:** Two consecutive `fork()` calls create 3 processes (not 2)
- **Current code:**
  ```c
  childPid1 = fork();  // Creates 2 processes
  childPid2 = fork();  // Each process forks again = 4 total
  ```
- **Should be:** Fork once, then check PID and fork again only in parent

## Quick Checklist:
✅ Fix function name typo  
✅ Add return statements  
✅ Parent closes both pipe ends  
✅ Child2 uses correct function and array  
✅ Children close FDs after dup2()  
✅ Fix double fork logic

# Summary of All Shell Issues

## 1. **Pipe and Redirection Conflicts**

**Problem:** You cannot redirect the same output stream to multiple destinations.

**Invalid:**
```bash
cat file > output1 | head > output2
```
- `cat`'s stdout can't go to BOTH a file AND a pipe

**Valid:**
```bash
cat < input | head > output
```
- Different commands' streams are redirected (no conflict)

---

## 2. **Zombie Process Cleanup**

**Problem:** When child processes finish, they become zombies if the parent doesn't `wait()` for them.

**What happens:**
```bash
sleep 1 | sleep 10
```
- After 1 second, `sleep 1` finishes
- If you don't wait for it, it becomes a zombie
- If you show the prompt too early, `sleep 10` is still running

**Solution:**
- Use `waitpid()` or `wait()` to reap ALL child processes
- Use `WIFEXITED(status)` to check if process exited normally
- Use `WIFSIGNALED(status)` to check if process was killed by signal
- Only show prompt after ALL processes are cleaned up

---

## 3. **Key Requirements**

**Error Handling:**
- Check all system call return values (< 0 means error)
- Include keyword "invalid" in error messages
- Use `perror()` for system error reporting

**Code Organization:**
- Follow DRY principle (Don't Repeat Yourself)
- Split code into multiple files/modules
- Use functions for repeated logic

**Memory Management:**
- Check for memory leaks using valgrind or sanitizers
- Fix all memory errors before submission

**Submission:**
- Put code in `project2b` directory
- Include source files and Makefile only (no binaries)
- Create tarball: `tar zcvf project2b.tar.gz project2b`
- Submit to Canvas for auto-grading
~~~