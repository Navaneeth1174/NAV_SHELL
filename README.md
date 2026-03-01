# NAV_SHELL
A Unix-type Shell Implementation in C 
I built this project because I wanted to learn C and Linux at the same time. I decided to build a shell from scratch.
🛠 What I did:

    Writing in C: I used C to handle all the memory management (malloc, free) and pointers. It was a great way to learn how to keep code efficient and leak-free.

    Linux Internals: I focused on how the OS actually runs commands. I implemented the "Big Five" (ls, echo, grep, cd, pwd) and learned how to use fork() to create new processes.

    Handling Variables: I wrote an expander so that if you type $USER or $PATH, the shell knows how to look up those values and swap them out.

    Pipes & Redirection: I set up pipe() and dup2() so you can chain commands together, like ls | grep .c.
