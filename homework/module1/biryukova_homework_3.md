# Домашнє завдання 3
# Завдання 1
# 1. ubuntu@ubuntu:~$ ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.2 166800 10716 ?        Ss   06:48   0:06 /sbin/init ma
root           2  0.0  0.0      0     0 ?        S    06:48   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    06:48   0:00 [pool_workque
root           4  0.0  0.0      0     0 ?        I<   06:48   0:00 [kworker/R-rc
root           5  0.0  0.0      0     0 ?        I<   06:48   0:00 [kworker/R-rc
root           6  0.0  0.0      0     0 ?        I<   06:48   0:00 [kworker/R-sl
root           7  0.0  0.0      0     0 ?        I<   06:48   0:00 [kworker/R-ne
root          10  0.0  0.0      0     0 ?        I<   06:48   0:00 [kworker/0:0H
root          12  0.0  0.0      0     0 ?        I<   06:48   0:00 [kworker/R-mm
root          13  0.0  0.0      0     0 ?        I    06:48   0:00 [rcu_tasks_kt
root          14  0.0  0.0      0     0 ?        I    06:48   0:00 [rcu_tasks_ru
root          15  0.0  0.0      0     0 ?        I    06:48   0:00 [rcu_tasks_tr
root          16  0.0  0.0      0     0 ?        S    06:48   0:04 [ksoftirqd/0]
root          17  0.0  0.0      0     0 ?        I    06:48   0:14 [rcu_preempt]
root          18  0.0  0.0      0     0 ?        S    06:48   0:00 [migration/0]
root          19  0.0  0.0      0     0 ?        S    06:48   0:00 [idle_inject/
root          20  0.0  0.0      0     0 ?        S    06:48   0:00 [cpuhp/0]
root          21  0.0  0.0      0     0 ?        S    06:48   0:00 [cpuhp/1]
root          22  0.0  0.0      0     0 ?        S    06:48   0:00 [idle_inject/
root          23  0.0  0.0      0     0 ?        S    06:48   0:01 [migration/1]

# 2.ubuntu@ubuntu:~$ top

top - 12:25:49 up  5:36,  1 user,  load average: 0,32, 0,46, 0,76
Tasks: 213 total,   1 running, 212 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2,9 us,  4,5 sy,  0,0 ni, 92,1 id,  0,1 wa,  0,0 hi,  0,4 si,  0,0 st
MiB Mem :   3916,2 total,    406,5 free,   1878,6 used,   1631,1 buff/cache
MiB Swap:      0,0 total,      0,0 free,      0,0 used.    969,8 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND  
   4714 ubuntu    20   0  411824 132156  37648 S  13,1   3,3  14:43.24 Xorg     
   4956 ubuntu    20   0 4787392 380104  82968 S  11,8   9,5  27:57.22 gnome-s+ 
  17831 ubuntu    20   0  901008  53216  40596 S   4,3   1,3   0:02.45 gnome-t+ 
   1125 systemd+  20   0   14836   5632   4864 S   0,3   0,1   0:27.21 systemd+ 
  17929 ubuntu    20   0   24676   3968   3328 R   0,3   0,1   0:00.06 top      
      1 root      20   0  166800  10716   7132 S   0,0   0,3   0:06.56 systemd  
      2 root      20   0       0      0      0 S   0,0   0,0   0:00.05 kthreadd 
      3 root      20   0       0      0      0 S   0,0   0,0   0:00.00 pool_wo+ 
      4 root       0 -20       0      0      0 I   0,0   0,0   0:00.00 kworker+ 
      5 root       0 -20       0      0      0 I   0,0   0,0   0:00.00 kworker+ 
      6 root       0 -20       0      0      0 I   0,0   0,0   0:00.00 kworker+ 
      7 root       0 -20       0      0      0 I   0,0   0,0   0:00.00 kworker+ 

# 3. ubuntu@ubuntu:~$ echo $$
17864 

# Завдання 2
# 1. ubuntu@ubuntu:~$ sleep 1000 &
[1] 19020

# 2.ubuntu@ubuntu:~$ jobs
[1]+  Running                 sleep 1000 &

# 3.  ubuntu@ubuntu:~$ fg
sleep 1000

# 4.
^Z
[1]+  Stopped                 sleep 1000
ubuntu@ubuntu:~$ jobs -l
[1]+ 19020 Stopped                 sleep 1000
ubuntu@ubuntu:~$ kill -9 19020
ubuntu@ubuntu:~$ jobs
[1]+  Killed                  sleep 1000

# 5. ubuntu@ubuntu:~$ nohup sleep 500 &
[3] 19132
   
# Завдання 3
# 1. ubuntu@ubuntu:~$ nice -n 10 sleep 500 &
[1] 21360

# 2.ubuntu@ubuntu:~$ ps aux | grep sleep
ubuntu     21360  0.0  0.0  19864  1920 pts/0    SN   02:59   0:00 sleep 500
ubuntu     21371  0.0  0.0  20572  2432 pts/0    S+   03:00   0:00 grep --color=auto sleep
ubuntu@ubuntu:~$ renice -n 15 -p 21360
21360 (process ID) old priority 10, new priority 15

# 3.  ubuntu@ubuntu:~$ ulimit -a
real-time non-blocking time  (microseconds, -R) unlimited
core file size              (blocks, -c) 0
data seg size               (kbytes, -d) unlimited
scheduling priority                 (-e) 0
file size                   (blocks, -f) unlimited
pending signals                     (-i) 15075
max locked memory           (kbytes, -l) 501268
max memory size             (kbytes, -m) unlimited
open files                          (-n) 1024
pipe size                (512 bytes, -p) 8
POSIX message queues         (bytes, -q) 819200
real-time priority                  (-r) 0
stack size                  (kbytes, -s) 8192
cpu time                   (seconds, -t) unlimited
max user processes                  (-u) 15075
virtual memory              (kbytes, -v) unlimited
file locks                          (-x) unlimited

# Завдання 4
# 1. ubuntu@ubuntu:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           392M  1,6M  391M   1% /run
/dev/sr0        4,5G  4,5G     0 100% /cdrom
/cow            2,0G  815M  1,2G  42% /
tmpfs           2,0G     0  2,0G   0% /dev/shm
tmpfs           5,0M  8,0K  5,0M   1% /run/lock
tmpfs           2,0G     0  2,0G   0% /tmp
tmpfs           392M  168K  392M   1% /run/user/999

# 2.ubuntu@ubuntu:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           3,8Gi       1,9Gi       195Mi       842Mi       1,7Gi       905Mi
Swap:             0B          0B          0B

