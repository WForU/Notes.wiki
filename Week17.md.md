<h1>Notes</h1>

## Command Line

* ``` #? ``` : show the result for the previous command. 0 : succes, others : fail

* ``` set ``` : it can be used to display the system's environment brightening and its own defined variables

* ``` env ``` : to display the system environmental variables 

* ``` su - ``` : it's the same command as su but this one have a different environmental variables


***

## Zombie Process

Zombie processes in Linux are sometimes also referred to as defunct or dead processes. They’re processes that have completed their execution, but their entries are not removed from the process table

We can identify the list of zombies using the _ps_ command 

Ex:

```
$ ps ux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
shubh        9  0.0  0.0  16916  2760 tty1     S    Dec19   0:00 /bin/bash --login
shubh      108  0.0  0.0      0     0 tty1     Z    16:25   0:00 [zombie] <defunct> 
shubh      109  0.0  0.0  17384  1928 tty2     R    16:25   0:00 ps ux
```

As observed from the output, the Z in the STAT column or zombie or <defunct> pattern from the output of the _ps_ command can be used to identify the zombies.

### How To Clean?

* Killing the Parent Process

You can type this : 

```
kill -9 103
```

## Orphan Process

An orphan process in OS is one which is executing but it's parent process has terminated is called an orphan process, so the orphan process in Linux is adopted by a new process and this is called re-parenting. Reparenting is done by the kernel,when the kernel detects an orphan process in OS, and assigns a new parent process, New parent process asks the kernel for cleaning of the PCB of the orphan process and the new parent waits till the child completes its execution




