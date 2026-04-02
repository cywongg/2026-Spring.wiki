~~~
poll(), and epoll()
/* This is a reference socket server implementation that prints out the messages
 * received from clients. 
 *
 * It takes two arguments:
 * - server address
 * - server port
 *
 * */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <pthread.h>
#include <sys/socket.h>
#include <netinet/ip.h>
#include <arpa/inet.h>
#define MAX_PENDING 256
#define MAX_LINE 256
#define MAX_CLIENT 100


void perform_handshake(new_s){
    // init buffer for the handshake thread
    char buf[MAX_LINE];

    ////// first handshake
    // recieve the X message 
    memset(buf, 0, sizeof(buf));
    int bytes = recv(new_s, buf, sizeof(buf), 0);
    if (bytes < 0){
      perror("ERROR when receiving msg");
      // TODO: handle error 
    }
    // if (bytes > 0) {
    //   buf[bytes] = '\0';
    // }

    // print the received msg
    printf("%s\n", buf);
    fflush(stdout);

    //print it out
    // fputs(buf, stdout);

    ///second stage of processing
    //tokenize
    char* command = strtok(buf, " ");
    char* x = strtok(NULL, " ");
    //get the number & increment
    int y = atoi(x) + 1;
    
    //construct reply message & send it 
    char message[MAX_LINE];
    sprintf(message, "HELLO %d", y);
    int msg_len = strlen(message);
    send(new_s, message, msg_len, 0);

    ////// 2nd handshake
    /// 2nd layer
    // recieve the Z message 
    memset(buf, 0, sizeof(buf));
    bytes = recv(new_s, buf, sizeof(buf), 0);
    if (bytes < 0){
      perror("ERROR when receiving msg");
    }
    // if (bytes > 0) {
    //   buf[bytes] = '\0';
    // }

    // print the received msg
    printf("%s\n", buf);
    fflush(stdout);

    //tokenize
    command = strtok(buf, " ");
    char* z = strtok(NULL, " ");

    int expected_z = y + 1;
    if (atoi(z) != expected_z){
      perror("ERROR");
    }

    close(new_s);
}

// 2. ARGUMENT STRUCT (to pass multiple parameters)
struct handshake_args {
    int socket_fd;
};

// 3. WRAPPER FUNCTION (bridges pthread to your function)
void* perform_handshake_wrapper(void *arg) {
    // Cast the void* back to our specific struct type
    struct handshake_args *args = (struct handshake_args *)arg;
    
    // Call the original function with proper types
    perform_handshake(args->socket_fd);
    
    // Clean up the allocated memory
    free(arg);
    
    return NULL;
}

int main(int argc, char *argv[]) {
  // char* host_addr = argv[1];
  int port = atoi(argv[1]);

  /*setup passive open*/
  int s;
  if((s = socket(PF_INET, SOCK_STREAM, 0)) <0) {
    perror("simplex-talk: socket");
    exit(1);
  }

  /* Configure the server address */
  struct sockaddr_in sin;
  sin.sin_family = AF_INET; 
  // sin.sin_addr.s_addr = inet_addr(host_addr);
  sin.sin_addr.s_addr = INADDR_ANY;
  sin.sin_port = htons(port);
  // Set all bits of the padding field to 0
  memset(sin.sin_zero, '\0', sizeof(sin.sin_zero));

  /* Bind the socket to the address */
  if((bind(s, (struct sockaddr*)&sin, sizeof(sin)))<0) {
    perror("simplex-talk: bind");
    exit(1);
  }

  // connections can be pending if many concurrent client requests
  listen(s, MAX_PENDING);  

  /* wait for connection, then receive and print text */
  //TODO: recv the message and print it to the display

  int new_s;
  socklen_t len = sizeof(sin);
  pthread_t thread_array[MAX_CLIENT];
  int thread_count = 0 ;

  while(1) {
    if((new_s = accept(s, (struct sockaddr *)&sin, &len)) <0){
      perror("simplex-talk: accept");
      exit(1);
    }

    // Allocate memory for arguments
    struct handshake_args *args = malloc(sizeof(struct handshake_args));
    if (args == NULL) {
        perror("malloc failed");
        return 1;
    }

    // Fill the argument struct
    args->socket_fd = new_s;

    pthread_t thread_id;  // This will store the thread ID

    int result = pthread_create(&thread_id,   // Pointer to store thread ID
                               NULL,         // Default attributes
                               perform_handshake_wrapper,  // Wrapper function
                               args);        // Arguments to pass
    
    if (result != 0) {
        fprintf(stderr, "Main: pthread_create failed: %d\n", result);
        free(args);
        return 1;
    }


    // put id in thread array
    thread_array[thread_count] = thread_id;
    thread_count++;
    
    }
  return 0;
}




#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/ip.h>
#include <arpa/inet.h>

#define MAX_LINE 256

int main (int argc, char *argv[]) {
  char* host_addr = argv[1];
  int port = atoi(argv[2]);
  int init_sequence_number = atoi(argv[3]);

  /* Open a socket */
  int s;
  if((s = socket(PF_INET, SOCK_STREAM, 0)) <0){
    perror("simplex-talk: socket");
    exit(1);
  }

  /* Config the server address */
  struct sockaddr_in sin;
  sin.sin_family = AF_INET; 
  sin.sin_addr.s_addr = inet_addr(host_addr);
  sin.sin_port = htons(port);
  // Set all bits of the padding field to 0
  memset(sin.sin_zero, '\0', sizeof(sin.sin_zero));

  /* Connect to the server */
  if(connect(s, (struct sockaddr *)&sin, sizeof(sin))<0){
    perror("simplex-talk: connect");
    close(s);
    exit(1);
  }

  /*main loop: get and send lines of text */
  char message[MAX_LINE];
  // TODO: init the message HELLO X & send it over
  sprintf(message, "HELLO %d", init_sequence_number);
  int len = strlen(message);
  send(s, message, len, 0);


    char buf[MAX_LINE];
    // when receive any message 
    memset(buf, 0, sizeof(buf));
    int bytes = recv(s, buf, sizeof(buf), 0); 
    if (bytes < 0){
      perror("ERROR when receiving msg");
    }
    // if (bytes > 0) {
    //   buf[bytes] = '\0';
    // }

    // print the received msg
    printf("%s\n", buf);
    fflush(stdout);

    //tokenize
    char* command = strtok(buf, " ");
    char* number = strtok(NULL, " ");
    //get the number
    int y = atoi(number);

    // check if the number is expected
    int expected_y = init_sequence_number + 1;
    if (expected_y != y ){
        perror("error");
    } else {
        //increment
        int z  = y + 1;
        
        //construct reply message & send it 
        sprintf(message, "HELLO %d", z);
        int len = strlen(message);
        send(s, message, len, 0);
    }

    close(s);

  return 0;
}

~~~