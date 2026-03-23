~~~
Here's the complete example with all three components:

## Complete Working Example

```c
#include <pthread.h>
#include <stdlib.h>
#include <stdio.h>
#include <unistd.h>

// 1. ORIGINAL FUNCTION (your business logic - unchanged)
void perform_handshake(int socket_fd, char *buffer) {
    printf("Thread: Starting handshake on socket %d\n", socket_fd);
    printf("Thread: Buffer content: '%s'\n", buffer);
    
    // Simulate some work
    for (int i = 0; i < 3; i++) {
        printf("Thread: Working... (%d/3)\n", i + 1);
        sleep(1);
    }
    
    printf("Thread: Handshake complete for socket %d\n", socket_fd);
}

// 2. ARGUMENT STRUCT (to pass multiple parameters)
struct handshake_args {
    int socket_fd;
    char *buffer;
};

// 3. WRAPPER FUNCTION (bridges pthread to your function)
void* perform_handshake_wrapper(void *arg) {
    // Cast the void* back to our specific struct type
    struct handshake_args *args = (struct handshake_args *)arg;
    
    // Call the original function with proper types
    perform_handshake(args->socket_fd, args->buffer);
    
    // Clean up the allocated memory
    free(arg);
    
    return NULL;
}

// 4. MAIN FUNCTION (where we create the thread)
int main() {
    int new_s = 1234;          // Example socket
    char buf[] = "Hello from main thread!";  // Example buffer
    
    printf("Main: Preparing to create thread...\n");
    
    // Allocate memory for arguments
    struct handshake_args *args = malloc(sizeof(struct handshake_args));
    if (args == NULL) {
        perror("malloc failed");
        return 1;
    }
    
    // Fill the argument struct
    args->socket_fd = new_s;
    args->buffer = buf;
    
    pthread_t thread_id;  // This will store the thread ID
    
    // 5. CREATE THE THREAD
    printf("Main: Creating thread...\n");
    int result = pthread_create(&thread_id,   // Pointer to store thread ID
                               NULL,         // Default attributes
                               perform_handshake_wrapper,  // Wrapper function
                               args);        // Arguments to pass
    
    if (result != 0) {
        fprintf(stderr, "Main: pthread_create failed: %d\n", result);
        free(args);
        return 1;
    }
    
    printf("Main: Thread created successfully with ID: %lu\n", 
           (unsigned long)thread_id);
    
    // 6. MAIN THREAD CONTINUES WORKING
    printf("Main: Continuing main thread work...\n");
    for (int i = 0; i < 2; i++) {
        printf("Main: Doing main work... (%d/2)\n", i + 1);
        sleep(1);
    }
    
    // 7. WAIT FOR THE THREAD TO FINISH
    printf("Main: Waiting for thread to finish...\n");
    pthread_join(thread_id, NULL);
    
    printf("Main: Thread completed. Program exiting.\n");
    return 0;
}
```

## Compile and Run:

```bash
gcc -o thread_example thread_example.c -lpthread
./thread_example
```

## Expected Output:

```
Main: Preparing to create thread...
Main: Creating thread...
Main: Thread created successfully with ID: 140123456789760
Main: Continuing main thread work...
Thread: Starting handshake on socket 1234
Thread: Buffer content: 'Hello from main thread!'
Thread: Working... (1/3)
Main: Doing main work... (1/2)
Main: Doing main work... (2/2)
Thread: Working... (2/3)
Thread: Working... (3/3)
Thread: Handshake complete for socket 1234
Main: Waiting for thread to finish...
Main: Thread completed. Program exiting.
```

## Key Points:

1. **Original Function**: Stays clean with proper types
2. **Wrapper Function**: Handles the pthread type conversion  
3. **Argument Struct**: Packages multiple parameters into one
4. **Thread Creation**: Simple 4-parameter call
5. **Memory Management**: Allocate before thread, free in thread

This is the standard, simplest pattern for using pthreads with functions that have multiple arguments!
~~~