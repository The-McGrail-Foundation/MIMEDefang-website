Title: md-mx-ctrl(8) - man page
Description: md-mx-ctrl(8) is a command-line tool for communicating with mimedefang-multiplexor(8).
Author: gbechis
Slug: man_md-mx-ctrl
Status: published
Template: documentation

# MD-MX-CTRL

[NAME](#NAME)  
[SYNOPSIS](#SYNOPSIS)  
[DESCRIPTION](#DESCRIPTION)  
[OPTIONS](#OPTIONS)  
[COMMANDS](#COMMANDS)  
[ADDITIONAL COMMANDS](#ADDITIONAL-COMMANDS)  
[PERMISSIONS](#PERMISSIONS)  
[AUTHOR](#AUTHOR)  
[SEE ALSO](#SEE-ALSO)  

------------------------------------------------------------------------

## NAME <span id="NAME"></span>

md-mx-ctrl − Control mimedefang-multiplexor

## SYNOPSIS <span id="SYNOPSIS"></span>

**md-mx-ctrl** \[*options*\] *command*

## DESCRIPTION <span id="DESCRIPTION"></span>

***md-mx-ctrl*** is a command-line tool for communicating with
**mimedefang-multiplexor**(8).

## OPTIONS <span id="OPTIONS"></span>

|     |        |     |                             |     |
|-----|--------|-----|-----------------------------|-----|
|     | **−h** |     | Displays usage information. |     |

**−s** *path*

Specifies the path to the **mimedefang-multiplexor** socket. If not
specified, defaults to /var/spool/MIMEDefang/mimedefang-multiplexor.sock.

|  |  |  |  |
|----|----|----|----|
|  | **−i** |  | This flag causes **md-mx-ctrl** to sit in a loop, reading commands on standard input and printing results to standard output. It is intended for use by a monitoring program such as **watch-mimedefang**. |

## COMMANDS <span id="COMMANDS"></span>

The following commands are available:

|  |  |  |  |
|----|----|----|----|
|  | **help** |  | Lists the commands the multiplexor accepts. On the unprivileged socket (**mimedefang-multiplexor −a**) only the read-only commands are listed. |
|  | **free** |  | Prints the number of free (idle or stopped) workers. |

**status**

Prints the status of all worker Perl processes in human-readable format.

**rawstatus**

Prints the status of all worker Perl processes in a format easy to parse
by computer. The result is a single line with six words on it. The words
are separated by a single space character.

Each character in the first word corresponds to a worker, and is "I" for
an idle worker, "B" for a busy worker, "S" for a worker which is not
running, and "K" for a worker which has been killed, but has not yet
exited. A worker is "idle" if there is a running Perl process waiting to
do work. "Busy" means the Perl process is currently filtering a message.
"S" means there is no associated Perl process with the worker, but one
can be started if the load warrants. Finally, "K" means the worker Perl
process has been killed, but has yet to terminate.

The second word is the total number of messages processed since the
multiplexor started up. The third word is the total number of workers
which have been activated since the multiplexor started up. (That is,
it’s a count of the number of times the multiplexor has forked and
exec’d the Perl filter.)

The fourth word is the size of the queue for request queuing, and the
fifth word is the actual number of requests in the queue. The sixth word
is the number of seconds elapsed since the multiplexor was started.

**autoscale**

Displays the current autoscaling configuration and runtime state. The
output is a single line of key=value pairs:

**enabled** is 1 if autoscaling is active, 0 otherwise. **interval** is
the number of seconds between autoscale checks. **window**, **spare**,
**min_age**, **max_load** and **min_mem** are the corresponding settings
of **mimedefang-multiplexor**(8) (see **−k** there). **demand** is the
demand measured at the last check (busy workers plus queued and refused
requests), **window_peak** the highest demand in the window, and
**desired** the pool size the last check called for. **last_out_ago**
and **last_in_ago** are the number of seconds since the last worker was
started or stopped (-1 if it never happened). **started** and
**stopped** count the workers started (for any reason) and stopped by
the autoscaler since the multiplexor started. **blocked** is the number
of checks where the resource guard prevented a scale-out, and
**saturated** the number of checks where the demand had reached
*maxWorkers* with requests waiting or refused: if it keeps growing,
**−x** is too low.

Autoscaling is enabled with the **−k** option of
**mimedefang-multiplexor**(8).

**barstatus**

Prints the status of busy workers and queued requests in a nice "bar
chart" format. This lets you keep an eye on things with a script like
this:

while true ; do

|     |     |     |                      |
|-----|-----|-----|----------------------|
|     |     |     |                      |
|     |     |     | md-mx-ctrl barstatus |
|     |     |     |                      |
|     |     |     | sleep 1              |
|     |     |     | done                 |

**jsonstatus**

Prints the status of all worker Perl processes in JSON format.

|  |  |  |  |
|----|----|----|----|
|  | **histo** |  | Prints a histogram showing the number of workers that were busy each time a request was processed. A single line is printed for the numbers from 1 up to the maximum number of workers. Each line contains the count of busy workers (1, 2, 3 up to MX_MAXIMUM), a space, and the number of times that many workers were busy when a request was processed. |
|  | **load** |  | Prints a table showing "load averages" for the last 10 seconds, 1 minute, 5 minutes and 10 minutes. |

Each row in the table corresponds to a time interval, displayed in the
first column. The remaining columns in the table are:

**Msgs:** The number of messages scanned within the row’s time interval.

**Msgs/Sec:** The average number of messages scanned per second within
the row’s time interval.

**Avg Busy Workers:** The average number of busy workers whenever a
message was scanned. (If you are processing any mail at all, this number
will be at least 1, because there is always 1 busy worker when a message
is scanned.)

If you have the **watch**(1) command on your system, you can keep an eye
on the load with this command:

watch -n 10 md-mx-ctrl load

If you do not have **watch**, the following shell script is a less fancy
equivalent:

\#!/bin/sh

|     |     |     |                 |
|-----|-----|-----|-----------------|
|     |     |     | while true; do  |
|     |     |     |                 |
|     |     |     | clear           |
|     |     |     |                 |
|     |     |     | date            |
|     |     |     |                 |
|     |     |     | md-mx-ctrl load |
|     |     |     |                 |
|     |     |     | sleep 10        |
|     |     |     | done            |

**jsonload**

Returns the **load** data in JSON format.

**rawload**

Prints the load averages in computer-readable format. The format
consists of twenty-nine space-separated numbers:

The first four are integers representing the number of messages scanned
in the last 10 seconds, 1 minute, 5 minutes and 10 minutes.

The second four are floating-point numbers representing the average
number of busy workers in the last 10 seconds, 1 minute, 5 minutes and
10 minutes.

The third four are floating-point numbers representing the average time
per scan in milliseconds over the last 10 seconds, 1 minute, 5 minutes
and 10 minutes.

The fourth four are the number of worker activations (new workers
started) over the last 10 seconds, 1 minute, 5 minutes and 10 minutes.

The fifth four are the number of workers reaped (workers that have
exited) over the last 10 seconds, 1 minute, 5 minutes and 10 minutes.

The sixth four are the number of busy, idle, stopped and killed workers.

The seventh four are the number of messages processed, the number of
worker activations, the size of the request queue, and the number of
requests actually on the queue.

The final number is the number of seconds since the multiplexor was
started.

**load-relayok**

Similar to **load**, but shows timings for **filter_relay** calls.

**load-senderok**

Similar to **load**, but shows timings for **filter_sender** calls.

**load-recipok**

Similar to **load**, but shows timings for **filter_recipient** calls.

**jsonload-relayok**

Similar to **jsonload**, but shows timings for **filter_relay** calls.

**jsonload-senderok**

Similar to **jsonload**, but shows timings for **filter_sender** calls.

**jsonload-recipok**

Similar to **jsonload**, but shows timings for **filter_recipient**
calls.

**rawload-relayok**

Similar to **rawload**, but shows timings for **filter_relay** calls.
Note that the worker activation and reap statistics are present, but
always 0. They are only valid in a **rawload** command.

**rawload-senderok**

Similar to **rawload**, but shows timings for **filter_sender** calls.
Note that the worker activation and reap statistics are present, but
always 0. They are only valid in a **rawload** command.

**rawload-recipok**

Similar to **rawload**, but shows timings for **filter_recipient**
calls. Note that the worker activation and reap statistics are present,
but always 0. They are only valid in a **rawload** command.

**load1** *nsecs*

The **load1** command displays the load for various commands over the
last *nsecs* seconds, where *nsecs* is an integer from 10 to 600. The
**load1** command combines the output of **load**, **load-relayok**,
**load-senderokf** and **load-recipok** into one display.

You might use the command like this:

|     |     |                                 |
|-----|-----|---------------------------------|
|     |     | watch -n 10 md-mx-ctrl load1 60 |

**rawload1** *nsecs*

Returns the **load1** data in human-readable format. The result is a
line containing twenty-six space-separated numbers:

The first three numbers are the number of scans performed in the last
*nsecs* seconds, the average number of busy workers when a scan was
initiated and the average number of milliseconds per scan.

The second three are the same measurements for **filter_relay** calls.

The third three are the same measurements for **filter_sender** calls.

The fourth three are the same measurements for **filter_relay** calls.

The thirteenth through sixteenth numbers are the number of busy, idle,
stopped and killed workers, respectively.

The seventeenth number is the number of scans since
**mimedefang-multiplexor** was started.

The eighteenth number is the number of times a new worker has been
activated since program startup.

The nineteenth number is the size of the request queue and the twentieth
number is the actual number of queued requests.

The twenty-first number is the time since program startup and the
twenty-second number is a copy of *nsecs* for convenience.

The twenty-third through twenty-sixth numbers are the number of workers
currently executing a scan, relayok, senderok and recipok command
respectively.

**jsonload1** *nsecs*

Returns the **load1** data in JSON format.

**workers**

Displays a list of workers and their process IDs. Each line of output
consists of a worker number, a status (I, B, K, or S), and for idle or
busy workers, the process-ID of the worker. For busy workers, the line
may contain additional information about what the worker is doing. The
command **slaves** is a deprecated synonym for this command.

**busyworkers**

Similar to **workers**, but only outputs a line for each busy worker.
The command **busyslaves** is a deprecated synonym for this command.

**workerinfo** *n*

Displays information about worker number *n*. The command **slaveinfo**
is a deprecated synonym for this command.

**reread**

Forces **mimedefang-multiplexor** to kill all idle workers, and
terminate and restart busy workers when they become idle. This forces a
reread of filter rules.

|  |  |  |  |
|----|----|----|----|
|  | **hload** |  | Prints the hourly load of scan requests in computer-readable format: sixteen space-separated numbers. The first four are the number of messages processed in the last 1, 4, 12 and 24 hours; the second four are the average number of busy workers per request; the third four are the average time per request in milliseconds; and the last four are the number of seconds of history actually covered by each of the four windows. |

**hload-relayok**, **hload-senderok**, **hload-recipok**

Similar to **hload**, but for **filter_relay**, **filter_sender** and
**filter_recipient** calls.

|  |  |  |  |
|----|----|----|----|
|  | **msgs** |  | Prints the total number of messages scanned since the multiplexor started. |

**jsonworkers**, **jsonhisto**, **jsonmsgs**, **jsonhload**,
**jsonautoscale**, **jsonsnapshot**

Print worker, histogram, counter, hourly-load and autoscaling
information in JSON format. See "JSON STATUS COMMANDS" in
**mimedefang-multiplexor**(8).

## ADDITIONAL COMMANDS <span id="ADDITIONAL-COMMANDS"></span>

You can supply any other command and arguments to **md-mx-ctrl**. It
percent-encodes each command-line argument, glues the encoded arguments
together with a single space between each, and sends the result to the
multiplexor as a command. This allows you to send arbitrary commands to
your Perl workers. See the section "EXTENDING MIMEDEFANG" in
**mimedefang-filter**(5) for additional details.

## PERMISSIONS <span id="PERMISSIONS"></span>

**md-mx-ctrl** uses the multiplexor’s socket; therefore, it probably
needs to be run as *root* or the same user as
**mimedefang-multiplexor**.

## AUTHOR <span id="AUTHOR"></span>

**md-mx-ctrl** was written by Dianne Skoll \<dfs@roaringpenguin.com\>.
The **mimedefang** home page is *https://www.mimedefang.org/*.

## SEE ALSO <span id="SEE-ALSO"></span>

[mimedefang.pl(8)](man_mimedefang_pl.html), [mimedefang-filter(5)](man_mimedefang-filter.html), [mimedefang(8)](man_mimedefang.html),
[mimedefang-multiplexor(8)](man_mimedefang-multiplexor.html), [mimedefang-protocol(7)](man_mimedefang-protocol.html),
[mimedefang-dashboard(1)](man_mimedefang-dashboard.html), watch-mimedefang(8)

------------------------------------------------------------------------
