gcc -Wall -o crashlogger crashlogger.c
gcc -Wall -o buggy buggy.c

./crashlogger ./buggy
cat /tmp/crashdump_<PID>.log
