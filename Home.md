# Email Protocol Project Thing

Create an email protocol that can send emails between two users on two different email severs.

# Deliverables
## Sequence Diagram
Use Cases
1. Send a message to a user's that exists on the same server.
2. Send a message to a user's inbox that exists on a different server.
3. Read messages that have been sent to a users inbox.


# Code
## Files

1. client.c

   client.h header file

2. server.c

   server.h header file

3. header.h

   Header used by both client and server. Contains message header and other pound defines.

Message Header
```c
typedef struct message_s{
    char status_code[STATUS_CODE_LEN];
    char ip_source[IP_CHAR_LEN] ;
    char ip_dest[IP_CHAR_LEN] ;
    char user_source[MAX_USER_NAME];
    char user_dest[MAX_USER_NAME];
    char subject[MAX_SUBJECT];
    long header_len;
    char message[MAX_MESSAGE_LEN];
} message_t;
```



 






