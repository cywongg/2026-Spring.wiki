~~~
If your program is showing the correct output locally:
```
penn-shredder# ls -a /etc | head -2
.
..
penn-shredder# 
```

But the test is failing, there are a few possible issues:

## 1. **Echo of the Command**

The test regex is looking for:
```
.\n..\n
```

But your output might be:
```
ls -a /etc | head -2\n.\n..\n
```

The test might be expecting **just the output**, not the command echoed back. Check if you're supposed to echo the user's input or not.

**Quick check:** Does the test expect to see `ls -a /etc | head -2` in the output, or just `.` and `..`?

## 2. **Prompt Name Mismatch**

Your prompt is:
```c
char minishell[] = "penn-shredder# ";
```

But the assignment mentions `penn-sh>` in the examples. The test might be looking for a different prompt format.

**Check:** What should your prompt actually be? `penn-shredder#` or `penn-sh>`?

## 3. **Extra Whitespace or Formatting**

The regex `".\n.."` is very specific. Any extra spaces, tabs, or missing newlines will cause it to fail.

**Debug this by checking exact bytes:**

Add this temporary debug code after the pipe section completes:
```c
// Temporary debug - remove after fixing
fflush(stdout);
```

Or check your actual output vs expected by redirecting to a file:
```bash
./penn-shredder < test_input.txt > actual_output.txt
hexdump -C actual_output.txt
```

## 4. **Child Process execvp Failures**

If `execvp` fails in either child, it might print error messages that interfere with the output. Check if your error handling in the child processes is printing to stdout instead of stderr.

In your child processes:
```c
if (execvp(arg1[0], arg1) == -1) {
    perror("Error in execve. Invalid execve.");  // This goes to stderr, good
    // But make sure you're not printing anything to stdout
    exit(EXIT_FAILURE);
}
```

## 5. **Memory Errors Corrupting Output**

You're not freeing `arg1` and `arg2` arrays in the child processes before `execvp`. While `execvp` replaces the process image (so technically no leak), if `execvp` fails, you leak memory.

More importantly, check if you're freeing memory **in the parent** that the children are still using:

```c
// You free these in the parent while children might still be using them:
free(beforePipeCommandArray);
free(afterPipeCommandArray);
```

**This is a race condition!** The children might still be accessing these arrays when you free them in the parent.

## The Most Likely Culprit: Race Condition

Your children use `beforePipeCommandArray` and `afterPipeCommandArray`, but your parent frees them **immediately after closing pipes**, potentially before the children finish using them.

**Fix:**
```c
char** redirectionPipesWriterProcess(char** beforePipeCommandArray){
    char** arg1 = malloc(MAX_TOKENS*sizeof(char*));
    // ... your code copies pointers ...
    
    // Problem: arg1[i] points to beforePipeCommandArray[i]
    // If parent frees beforePipeCommandArray, arg1 has dangling pointers!
}
```

You need to either:
1. **Deep copy** the strings in `redirectionPipesWriterProcess` and `redirectionPipesReaderProcess`
2. **Don't free** `beforePipeCommandArray` and `afterPipeCommandArray` in parent until after both children exit

**Simplest fix - move the frees to after waiting:**

```c
else {
    close(fd[0]);
    close(fd[1]);
    
    // Wait for BOTH children first
    for (int i = 0; i < 2; i++) {
        wait(&status);
    }
    
    // NOW it's safe to free - children are done
    childPid1 = 0;
    childPid2 = 0;
    
    for (int i = 0; commandArray[i] != NULL; i++) {
        free(commandArray[i]);
    }
    free(commandArray);
    free(beforePipeCommandArray);  // Safe now
    free(afterPipeCommandArray);   // Safe now
}
```

This race condition could cause the children to read corrupted memory, leading to incorrect or missing output. Try this fix first!

Ah! The error message is saying the test **cannot find the output** (the `.` and `..` lines) in your program's output. This means the **output is being lost** or the prompt is appearing before the output is printed.

## The Real Issue: Output Timing

The test expects to see:
```
penn-shredder# ls -a /etc | head -2
.
..
penn-shredder# 
```

But your program is likely showing:
```
penn-shredder# ls -a /etc | head -2
penn-shredder#    (prompt appears too early, output is lost or mixed)
```

## Why This Happens

Your parent process closes the pipe file descriptors and shows the next prompt **before** the children finish writing their output:

```c
else {
    close(fd[0]);  // Parent closes pipe
    close(fd[1]);  // Parent closes pipe
    
    // Parent waits, but output might still be buffered in child 2
    wait(&status);
    
    // Prompt appears immediately - but child 2's output might not be flushed yet!
    writeToStdout(minishell);
}
```

## The Fix: Wait for BOTH Children

```c
else {
    close(fd[0]);
    close(fd[1]);
    
    // Wait for BOTH children to complete
    int status1, status2;
    
    // Wait for first child
    pid_t pid1 = wait(&status1);
    if (pid1 == -1) {
        perror("Error in child process termination");
        // cleanup
        exit(EXIT_FAILURE);
    }
    
    // Wait for second child
    pid_t pid2 = wait(&status2);
    if (pid2 == -1) {
        perror("Error in child process termination");
        // cleanup
        exit(EXIT_FAILURE);
    }
    
    // Check both terminated properly
    if ((!WIFEXITED(status1) && !WIFSIGNALED(status1)) ||
        (!WIFEXITED(status2) && !WIFSIGNALED(status2))) {
        // Handle error
    }
    
    childPid1 = 0;
    childPid2 = 0;
    
    // Free memory
    for (int i = 0; commandArray[i] != NULL; i++) {
        free(commandArray[i]);
    }
    free(commandArray);
    free(beforePipeCommandArray);
    free(afterPipeCommandArray);
}
```

## Alternative: Simpler Loop

```c
else {
    close(fd[0]);
    close(fd[1]);
    
    // Wait for both children
    for (int i = 0; i < 2; i++) {
        int status;
        pid_t finished = wait(&status);
        
        if (finished == -1) {
            perror("Error waiting for child");
            exit(EXIT_FAILURE);
        }
        
        if (!WIFEXITED(status) && !WIFSIGNALED(status)) {
            // Child didn't terminate properly, wait again
            i--;
        }
    }
    
    // Now both children are done, safe to show prompt
    childPid1 = 0;
    childPid2 = 0;
    
    // cleanup...
}
```

## Why You See Output Locally But Test Fails

When you test locally interactively, there's more time between operations. The autograder runs very quickly and captures output programmatically. If your prompt appears before child 2 flushes its output buffer, the test captures:

```
ls -a /etc | head -2penn-shredder# 
```

No newlines, no actual output - just the command echoed and the prompt.

The fix ensures both children **complete execution and flush their buffers** before the next prompt appears.
~~~