~~~
commandArray1 = createArrayOfTokensBeforePipe()
commandArray2 = createArrayOfTokensAfterPipe()
int fd[2];
pipe(fd)
childPid1 = fork();
char** createArrayOfTokensAfterPipe (char** commandArray)
- if(childPid1 == 0): //writer process
-char** args1= malloc()
- redirectionPipesWriterProcess()
- close read end
- dup2 (fd[1], STDOUT
_
FILENO)
- execvp (args1[0], args1)
char** redirectionsPipeWriterProcess():
while(commandArray1[m] != NULL
Invalid
Yes
childPid2 = fork // fork in the parent process
- if(childPid2 == 0): //Reader process
-char** args2= malloc()
- redirectionsPipeReaderProcess()
- close write end
- dup2 (fd[0], STDIN
_
FILENO)
- execvp (args2[0], args2)
commandArray1[m]
== >
No
commandArray1[m]
== <
No
Yes
- check for redirections count as
per instrructions
-redirectionsSTDINtoFile(
tokenAfter<);
-parent to wait for both the children
-set both childPids to zero
populate args1 (for example for
"cat < penshell"
, args[0] = cat,
args[1] = NULL
void redirectionsSTDINtoFile(char*
tokenAfter<)
char** redirectionsPipeReaderProcess():
dup2()
Return arg1
while(commandArray2[m] != NULL
commandArray2[m] == >
No
commandArray2[m] == <
No
Yes
Yes
- check for redirections count as
per instrructions
-redirectionsSTDOUTtoFile(
tokenAfter<);
void redirectionsSTDOUTtoFile(char* tokenAfter>)
dup2()
Invalid
populate args2 (for example for
"head > output"
, args2[0] =
head, args2[1] = NULL
~~~