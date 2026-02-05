## Title

Errno 24 "Too many open files" when embedding many PDFs with Ollama on macOS

## Body

Description
When embedding ~220 PDFs in open-webui on macOS using Ollama embeddings (Snowflake / Granite), the process repeatedly crashed around PDF #114. The crash did not occur when using the default transformers embedding. This happened on a modern Mac with sufficient RAM. The same corpus completed successfully on an older/smaller PC, suggesting the issue is not simply memory.

System

macOS: Tahoe 26.2
open-webui: package open-webui 0.7.2 (Python 3.11.9)
Ollama: 0.12.3

Observed errors

Primary error: OSError: [Errno 24] Too many open files
Additional traces/warnings: "coroutine '...' was never awaited" and asyncio/event-loop errors (socketpair / _make_self_pipe failure).
lsof showed many open file descriptors on the open-webui process (a mix of sockets and files) before the crash.

Steps to reproduce

Start open-webui.
Upload ~220 PDF files and choose Ollama embeddings (Snowflake or Granite).
Observe process crash around PDF ~114 with Errno 24.

Diagnosis

In my shell, ulimit -n returned a soft limit of 256.
The open-webui process had several hundred open file descriptors before failure (lsof output). The traces indicate async loop/socket resources were not closed properly (coroutine warnings + event-loop errors).

Temporary workaround that solved it for me

Start open-webui from a shell after raising the soft file descriptor limit:
Run: ulimit -n 65536
Then: open-webui serve (in the same shell so the process inherits the higher limit)
After doing this, the embedding completed without hitting Errno 24.
Stopping open-webui with Ctrl+C (SIGINT) was sufficient and allowed a clean restart.

Suggested areas for investigation / fixes

Investigate resource handling when using Ollama embeddings: ensure sockets and files are closed correctly and that async coroutines are awaited in all code paths (including error paths).
Reproduce with many small PDFs sequentially to confirm whether file descriptors accumulate. 

Add limits or throttling to embedding flows (or explicit cleanup) to avoid opening too many concurrent sockets/streams. 
Add defensive logging when FD usage grows beyond a threshold.

Recommended logs / info to attach when debugging

Full stack trace showing OSError and asyncio trace.
Output of ulimit -n before running.
Output of launchctl limit maxfiles.
A 20–50 line excerpt from lsof -p <PID> for open-webui captured right before the crash (to show top open descriptors).
Number of PDFs processed before the crash (≈114).
How open-webui and Ollama were started (CLI in terminal vs GUI/LaunchAgent).

Quick commands to collect useful info (copy/paste) I am not a pro, and was aided by AI

### before run
  ulimit -n
  launchctl limit maxfiles

### while embedding (find PID first)
  pgrep -f open-webui
  PID=$(pgrep -f open-webui)

### check open FD count and top types
  lsof -p $PID | wc -l
  lsof -p $PID | awk '{print $5}' | sort | uniq -c | sort -nr | head -n 30

### capture a 50-line lsof excerpt
  lsof -p $PID | sed -n '1,50p' > openwebui_lsof_excerpt.txt

### capture stack trace / server logs (if available) and attach

