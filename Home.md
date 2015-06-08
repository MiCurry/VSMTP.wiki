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



 






