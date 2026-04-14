~~~
Yes, exactly! Changing to strtok(buf, " \n\r") tells strtok to treat spaces, newlines (\n), and carriage returns (\r) all as delimiters to skip over.

So when that lone "\n" arrives:

Old code: strtok(buf, " ") sees "\n" as a valid token, returns "\n", then the next strtok returns NULL → crash
New code: strtok(buf, " \n\r") sees "\n" as a delimiter, skips it entirely, returns NULL immediately → you can check if command == NULL and skip processing that buffer
You should add a check right after:

c
char* command = strtok(buf, " \n\r");
if (command == NULL) {
    continue;  // Empty message, ignore it
}
char* number = strtok(NULL, " \n\r");
if (number == NULL) {
    // Malformed message, close this client
    continue;
}

This makes your parser defensive against empty messages, stray newlines, and partial reads. It won't crash anymore when that \n shows up alone.


Yes, exactly! That error message [ERROR #413] Failed to Process Line: "" is the smoking gun that proves the autograder's client is receiving an empty string.

Here's what's happening:

On the server side:

Client #3 sends "HELLO 5751\n"
First recv(): gets "HELLO 5751" → server processes it, sends back "HELLO 5752"
Second recv(): gets just "\n" → server crashes because strtok(buf, " ") treats it as a token, returns NULL to atoi()
On the client side (autograder's perspective):

Client #3 receives the server's response "HELLO 5752"
Client #3 tries to read again (expecting nothing, or waiting for connection close)
But the TCP connection is still open, and recv() returns 0 bytes or just gets an empty buffer
The autograder tries to parse this empty response and gets ""
Error: Failed to Process Line: ""
The "" means the autograder's client got an empty/malformed response because your server crashed after processing the stray \n. Once the server process dies, all remaining clients (#4 through #19) are connected to a dead socket, so they also get empty responses or connection errors.

That's why clients #0, #1, #2 succeeded (they finished before the crash) but #3 onwards all failed with the same "" error. The \n killed your server right at client #3's second message.


---
When you call fcntl(s, F_SETFL, O_NONBLOCK), you're not targeting a specific function like accept() or recv(). You're setting a property of the socket itself at the operating system level.

Think of the socket as an object with attributes. One of those attributes is "blocking mode." When you set O_NONBLOCK, you're flipping a flag on that socket that says "all I/O operations on this socket should be non-blocking."

How the OS enforces it:

Once you set O_NONBLOCK on a socket:

Any function that does I/O on that socket (accept(), recv(), send(), read(), write()) automatically becomes non-blocking
The kernel checks this flag every time one of these functions is called
If data isn't immediately available, instead of putting your process to sleep, the kernel returns -1 with errno = EAGAIN
So you're not saying "make accept() non-blocking" specifically. You're saying "make this socket non-blocking," and that affects every blocking operation you perform on it.

That's why you need to set it on both:

The listening socket s → makes accept(s, ...) non-blocking
Each client socket new_s → makes recv(new_s, ...) and send(new_s, ...) non-blocking
The flag lives with the socket, not with the function call.
~~~