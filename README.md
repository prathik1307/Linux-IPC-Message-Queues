# Linux-IPC-Message-Queues
Linux IPC-Message Queues

# AIM:
To write a C program that receives a message from message queue and display them

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux message queues API 

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## C program that receives a message from message queue and display them
### writer.c
```

#include <stdio.h>
#include <stdlib.h>
#include <sys/ipc.h>
#include <sys/msg.h>
#include <string.h>

struct message {
    long msg_type;
    char msg_text[100];
};

int main()
{
    key_t key = 1234;
    int msgid;

    struct message msg;

    msgid = msgget(key, 0666 | IPC_CREAT);

    if (msgid == -1) {
        perror("msgget");
        return 1;
    }

    msg.msg_type = 1;
    strcpy(msg.msg_text, "HelloWorld");

    printf("Write Data : %s\n", msg.msg_text);

    if (msgsnd(msgid, &msg, sizeof(msg.msg_text), 0) == -1) {
        perror("msgsnd");
        return 1;
    }

    printf("Data send is : %s\n", msg.msg_text);

    return 0;
}

```

### reader.c
```

#include <stdio.h>
#include <stdlib.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct message {
    long msg_type;
    char msg_text[100];
};

int main()
{
    key_t key = 1234;
    int msgid;

    struct message msg;

    msgid = msgget(key, 0666);

    if (msgid == -1) {
        perror("msgget");
        return 1;
    }

    if (msgrcv(msgid, &msg, sizeof(msg.msg_text), 1, 0) == -1) {
        perror("msgrcv");
        return 1;
    }

    printf("Data Received is : %s\n", msg.msg_text);

    msgctl(msgid, IPC_RMID, NULL);

    return 0;
}
```




## OUTPUT
<img width="870" height="473" alt="image" src="https://github.com/user-attachments/assets/f871cf47-e8de-4b56-8f1b-e7192f6d15cc" />





# RESULT:
The programs are executed successfully.
