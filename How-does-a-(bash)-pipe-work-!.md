# Disclaimer

Even though this document will talk about bash behavior with pipes, neither the actual subject at the writing nor any staff member said that pipex should work like in bash. This document is simply explaining how it works.

# TLDR

A list of pipes in bash works as follows:
1. A [pipe(7)](https://linux.die.net/man/7/pipe) is created for each `|` commands in the line.
2. All the commands are then executed at the same time in different processes, using the input and output of the pipe.
    - Once a command has ended, it closes its side of the pipe.
3. The top process waits for all commands to end, and it returns the exit status of the last command in the pipeline.