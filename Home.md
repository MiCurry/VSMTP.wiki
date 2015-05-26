# Email Protocol Project Thing

Create an email protocol that can send emails between two users on two different email severs.



# Files


## client.c
*client.h header file*



## sever.c
*sever.h header file*

## header.h

Header used by both client and server. Contains message header and other pound defines.

Message Header

````typedef struct message_s{```
    ````char status_code[STATUS_CODE_LEN];```
    ````char ip_source[IP_CHAR_LEN] ;```
    ````char ip_dest[IP_CHAR_LEN] ;```
    ````char user_source[MAX_USER_NAME];```
    ````char user_dest[MAX_USER_NAME];```
    ````char subject[MAX_SUBJECT];```
    ````long header_len;```
    ````char message[MAX_MESSAGE_LEN];```
````} message_t;````



To-Do List
==========

 






