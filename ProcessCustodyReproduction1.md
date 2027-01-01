# Process Custody Reproduction --- Consolidated Handoff

**Date:** 2027-01-01\
**Project:** `ProcessCustodyRepro`\
**Environment:** Windows 11 Pro, Version 26H2, OS Build 26300.9711\
**Purpose:** Hand off the current Win32 process/job-object custody
investigation, including the A/B/C runs and their evidentiary limits.

------------------------------------------------------------------------

## 1. Investigation question

The harness investigates whether a supervisor can terminate and observe
worker processes created by a separate creator process, including
scenarios where the creator is terminated at controlled points in the
process-creation and handle-transfer sequence.

The scenarios must remain distinct:

-   **A --- Before worker creation:** Creator is terminated at an
    application-controlled checkpoint before calling `CreateProcessW`.
-   **B --- After worker creation, before handle transfer:** Creator
    successfully calls `CreateProcessW` and the worker is associated
    with the job, then Creator is terminated before duplicating the
    worker process handle into Supervisor.
-   **C --- After handle transfer:** Creator successfully creates the
    worker, associates it with the job, duplicates the worker process
    handle into Supervisor, and then is terminated.
-   **D/E --- Timing/stress:** Timing-dependent cases. These are not
    deterministic proofs of an internal kernel transition and should be
    described only as timing observations.

The checkpoints are application-controlled pauses. They do not pause
execution inside `CreateProcessW` and do not establish the state of any
internal kernel transition.

------------------------------------------------------------------------

## 2. Project and build

The project directory is:

``` text
C:\Users\nguyen\ProcessCustodyRepro
```

Project files:

-   `CMakeLists.txt`
-   `Creator.cpp`
-   `Supervisor.cpp`
-   `Controller.cpp`
-   `Worker.cpp`
-   `README.md`

The project builds four executables:

-   `Creator.exe`
-   `Supervisor.exe`
-   `Controller.exe`
-   `Worker.exe`

Build configuration:

-   C++17
-   `_WIN32_WINNT=0x0A00`
-   MSVC `/W4` and `/EHsc`
-   `advapi32` linked where needed

Build commands from the project root:

``` powershell
cmake -S . -B build
cmake --build build --config Debug
```

Run commands from `build\Debug`:

``` powershell
.\Controller.exe A
.\Controller.exe B
.\Controller.exe C
```

The controller launches child processes with inherited console handles
(creation flags `0`) so component logs appear in one console.

------------------------------------------------------------------------

## 3. Harness behavior relevant to interpretation

### Creator

The Creator:

1.  Opens the named job object.
2.  Opens the Supervisor process with `PROCESS_DUP_HANDLE`.
3.  Creates the worker suspended using
    `CREATE_SUSPENDED | EXTENDED_STARTUPINFO_PRESENT`.
4.  Supplies `PROC_THREAD_ATTRIBUTE_JOB_LIST` through the extended
    startup information to associate the worker with the job at
    creation.
5.  Calls `IsProcessInJob` immediately after successful
    `CreateProcessW`.
6.  In C, duplicates the worker process handle into Supervisor with:
    -   `PROCESS_TERMINATE`
    -   `SYNCHRONIZE`
    -   `PROCESS_QUERY_LIMITED_INFORMATION`
7.  Publishes the remote handle value to a temporary ledger file for
    Supervisor.
8.  In D/E, resumes the worker and introduces timing-dependent behavior.

A and B intentionally do not duplicate the worker process handle into
Supervisor. C does.

The deterministic A/B/C worker is created suspended. D/E resume the
worker and are materially different timing/stress scenarios.

### Checkpoints

The checkpoint function opens a named event, signals it, logs the
checkpoint, and sleeps for 1.5 seconds to give the controller an
opportunity to terminate Creator.

The current observed B and C logs explicitly report:

``` text
CHECKPOINT name=... signalled=1
```

This is stronger than a log that merely prints the checkpoint name: it
records that `SetEvent` succeeded.

### Supervisor

The Supervisor waits for a shutdown event. When requested, it calls
`TerminateJobObject`, performs repeated termination passes, and queries
the job's process list.

In C, it also uses the process handle duplicated into its own process to
wait for the worker and query its exit code.

The repeated `RETERMINATE` lines are repeated calls/observations within
one run, not independent test runs.

------------------------------------------------------------------------

## 4. Environment

The user confirmed the environment using `winver`:

> Windows 11 Pro, Version 26H2, OS Build 26300.9711.

`Get-ComputerInfo` separately reported `Windows 10 Pro`, version `2009`,
build `26300`. This product-name/version-field inconsistency was not
used as the authoritative OS identification. The `winver` identification
above is the environment value to carry into the report.

All three current A/B/C runs were performed on this environment on
2027-01-01.

------------------------------------------------------------------------

## 5. Test A --- Creator terminated before worker creation

### Intended sequence

1.  Supervisor becomes ready.
2.  Creator reaches `BEFORE_CREATE`.
3.  Controller observes the checkpoint and terminates Creator.
4.  Supervisor is asked to shut down and terminates the job.
5.  Supervisor queries the job process list.

### Observed log

``` text
PS C:\Users\nguyen\ProcessCustodyRepro\build\Debug> ./Controller A
2027-01-01T04:14:49.597 CONTROLLER supervisor ready
2027-01-01T04:14:49.597 SUPERVISOR PID=1208 ready; waiting for shutdown event
2027-01-01T04:14:49.605 CONTROLLER creator started
2027-01-01T04:14:49.615 CONTROLLER checkpoint observed; terminating creator
TerminateProcess(creator)=1 error=0
2027-01-01T04:14:49.617 CONTROLLER requesting supervisor emergency shutdown
2027-01-01T04:14:49.617 SUPERVISOR PID=1208 shutdown requested; calling TerminateJobObject
TerminateJobObject=1 error=0
RETERMINATE pass=1 result=1 error=0
RETERMINATE pass=2 result=1 error=0
RETERMINATE pass=3 result=1 error=0
RETERMINATE pass=4 result=1 error=0
RETERMINATE pass=5 result=1 error=0
RETERMINATE pass=6 result=1 error=0
RETERMINATE pass=7 result=1 error=0
RETERMINATE pass=8 result=1 error=0
RETERMINATE pass=9 result=1 error=0
RETERMINATE pass=10 result=1 error=0
RETERMINATE pass=11 result=1 error=0
RETERMINATE pass=12 result=1 error=0
RETERMINATE pass=13 result=1 error=0
RETERMINATE pass=14 result=1 error=0
RETERMINATE pass=15 result=1 error=0
NO_TRANSFER_LEDGER error=2
JOB_PROCESS_LIST count=0
2027-01-01T04:14:51.270 SUPERVISOR PID=1208 supervisor exit
FINAL creatorExit=0x0000E100 supervisorExit=0x00000000 creatorWait=0 supervisorWait=0
2027-01-01T04:14:51.274 CONTROLLER collect process snapshot for matching job PIDs with external tools if needed
```

### Interpretation

-   Controller observed the pre-create checkpoint and terminated
    Creator.
-   Creator's exit code was `0xE100`, the harness's
    controller-termination marker.
-   There is no `CREATE` log or worker PID in this run.
-   Supervisor's `TerminateJobObject` call returned success.
-   Final job process-list count was zero.
-   `NO_TRANSFER_LEDGER error=2` is expected because A does not transfer
    a worker process handle; error 2 is `ERROR_FILE_NOT_FOUND`.

**What A establishes:** In this run, Creator was terminated at the
application-controlled checkpoint before the worker-creation call. No
worker was created by this run.

**What A does not establish:** It says nothing about Creator being
terminated while Windows is internally executing `CreateProcessW`.

------------------------------------------------------------------------

## 6. Test B --- Creator terminated after worker creation, before handle transfer

### Intended sequence

1.  Creator calls `CreateProcessW`.
2.  Creator confirms worker job membership with `IsProcessInJob`.
3.  Creator signals `AFTER_CREATE_BEFORE_TRANSFER`.
4.  Controller observes the checkpoint and terminates Creator before any
    worker process handle is duplicated into Supervisor.
5.  Supervisor terminates the job and queries its process list.

### Observed log

``` text
PS C:\Users\nguyen\ProcessCustodyRepro\build\Debug> ./Controller B
2027-01-01T04:12:05.024 CONTROLLER supervisor ready
2027-01-01T04:12:05.024 SUPERVISOR PID=13708 ready; waiting for shutdown event
2027-01-01T04:12:05.054 CONTROLLER creator started
CREATE ok=1 err=0 workerPid=5416 threadId=13548 IsProcessInJob=1 result=1 gle=0
CHECKPOINT name=AFTER_CREATE_BEFORE_TRANSFER signalled=1
2027-01-01T04:12:05.063 CONTROLLER checkpoint observed; terminating creator
TerminateProcess(creator)=1 error=0
2027-01-01T04:12:05.065 CONTROLLER requesting supervisor emergency shutdown
2027-01-01T04:12:05.065 SUPERVISOR PID=13708 shutdown requested; calling TerminateJobObject
TerminateJobObject=1 error=0
RETERMINATE pass=1 result=1 error=0
RETERMINATE pass=2 result=1 error=0
RETERMINATE pass=3 result=1 error=0
RETERMINATE pass=4 result=1 error=0
RETERMINATE pass=5 result=1 error=0
RETERMINATE pass=6 result=1 error=0
RETERMINATE pass=7 result=1 error=0
RETERMINATE pass=8 result=1 error=0
RETERMINATE pass=9 result=1 error=0
RETERMINATE pass=10 result=1 error=0
RETERMINATE pass=11 result=1 error=0
RETERMINATE pass=12 result=1 error=0
RETERMINATE pass=13 result=1 error=0
RETERMINATE pass=14 result=1 error=0
RETERMINATE pass=15 result=1 error=0
NO_TRANSFER_LEDGER error=2
JOB_PROCESS_LIST count=0
2027-01-01T04:12:06.712 SUPERVISOR PID=13708 supervisor exit
FINAL creatorExit=0x0000E100 supervisorExit=0x00000000 creatorWait=0 supervisorWait=0
2027-01-01T04:12:06.716 CONTROLLER collect process snapshot for matching job PIDs with external tools if needed
```

### Interpretation

-   `CreateProcessW` succeeded (`ok=1`, `err=0`).
-   Worker PID was `5416`; initial thread ID was `13548`.
-   `IsProcessInJob` returned success (`result=1`) and `TRUE`
    (`inJob=1`).
-   Creator signalled `AFTER_CREATE_BEFORE_TRANSFER`.
-   Controller observed that checkpoint and successfully terminated
    Creator (`TerminateProcess=1`, `error=0`).
-   Creator exit code was `0xE100`.
-   Supervisor's `TerminateJobObject` call returned success.
-   Final job process-list count was zero.
-   `NO_TRANSFER_LEDGER error=2` is expected because B deliberately does
    not duplicate a worker process handle into Supervisor.

**What B establishes:** The worker was successfully created and observed
as a member of the job before Creator was terminated at the
post-create/pre-transfer application checkpoint. Supervisor subsequently
terminated the job and observed an empty job process list.

**Evidence limitation:** B has no individually retained worker process
handle in Supervisor. Therefore, this run does not provide an individual
worker `WaitForSingleObject` result or worker exit code. The final zero
count is job-level evidence, not a substitute for a per-process
wait/exit-code observation.

### Earlier invalid B attempt

An earlier B attempt was inconclusive because the source used for that
run did not contain the B checkpoint after the `CREATE` log. Creator
therefore exited normally and the controller timed out waiting for a
checkpoint that was never signalled. That earlier run must not be
combined with or presented as the successful B evidence above. The B run
documented in this section is the corrected run.

------------------------------------------------------------------------

## 7. Test C --- Creator terminated after handle transfer

### Intended sequence

1.  Creator calls `CreateProcessW`.
2.  Creator confirms worker job membership.
3.  Creator duplicates the worker process handle into Supervisor.
4.  Creator signals `AFTER_HANDLE_TRANSFER`.
5.  Controller observes the checkpoint and terminates Creator.
6.  Supervisor terminates the job.
7.  Supervisor waits on its retained worker process handle and queries
    the worker exit code.
8.  Supervisor queries the job process list.

### Observed log

``` text
PS C:\Users\nguyen\ProcessCustodyRepro\build\Debug> ./Controller C
2027-01-01T04:14:53.214 SUPERVISOR PID=748 ready; waiting for shutdown event
2027-01-01T04:14:53.214 CONTROLLER supervisor ready
2027-01-01T04:14:53.218 CONTROLLER creator started
CREATE ok=1 err=0 workerPid=13652 threadId=9112 IsProcessInJob=1 result=1 gle=0
DUPLICATE ok=1 error=0 remoteHandle=00000000000000C8 workerPid=13652
CHECKPOINT name=AFTER_HANDLE_TRANSFER signalled=1
2027-01-01T04:14:53.234 CONTROLLER checkpoint observed; terminating creator
TerminateProcess(creator)=1 error=0
2027-01-01T04:14:53.246 CONTROLLER requesting supervisor emergency shutdown
2027-01-01T04:14:53.246 SUPERVISOR PID=748 shutdown requested; calling TerminateJobObject
TerminateJobObject=1 error=0
RETERMINATE pass=1 result=1 error=0
RETERMINATE pass=2 result=1 error=0
RETERMINATE pass=3 result=1 error=0
RETERMINATE pass=4 result=1 error=0
RETERMINATE pass=5 result=1 error=0
RETERMINATE pass=6 result=1 error=0
RETERMINATE pass=7 result=1 error=0
RETERMINATE pass=8 result=1 error=0
RETERMINATE pass=9 result=1 error=0
RETERMINATE pass=10 result=1 error=0
RETERMINATE pass=11 result=1 error=0
RETERMINATE pass=12 result=1 error=0
RETERMINATE pass=13 result=1 error=0
RETERMINATE pass=14 result=1 error=0
RETERMINATE pass=15 result=1 error=0
RETAINED_HANDLE pid=13652 handle=00000000000000C8 wait=0 exitQuery=1 exitCode=0x0000E001
JOB_PROCESS_LIST count=0
2027-01-01T04:14:54.872 SUPERVISOR PID=748 supervisor exit
FINAL creatorExit=0x0000E100 supervisorExit=0x00000000 creatorWait=0 supervisorWait=0
2027-01-01T04:14:54.874 CONTROLLER collect process snapshot for matching job PIDs with external tools if needed
```

### Interpretation

-   `CreateProcessW` succeeded (`ok=1`, `err=0`).
-   Worker PID was `13652`; initial thread ID was `9112`.
-   `IsProcessInJob` returned success and `TRUE`.
-   `DuplicateHandle` succeeded (`ok=1`, `error=0`).
-   The remote handle value in Supervisor was `0xC8`.
-   Creator signalled `AFTER_HANDLE_TRANSFER`.
-   Controller observed the checkpoint and successfully terminated
    Creator (`TerminateProcess=1`, `error=0`).
-   Creator exit code was `0xE100`.
-   Supervisor's `TerminateJobObject` call returned success.
-   Supervisor waited on the duplicated worker process handle; `wait=0`
    corresponds to `WAIT_OBJECT_0`.
-   `GetExitCodeProcess` succeeded (`exitQuery=1`) and reported
    `0xE001`, the worker/job termination code configured by the harness.
-   Final job process-list count was zero.

**What C establishes:** In this run, Supervisor retained a usable worker
process handle after Creator was terminated. Supervisor successfully
terminated the job, waited until the worker process handle became
signalled, and retrieved the worker exit code `0xE001`.

This is the strongest per-process observation among A/B/C because it
includes a supervisor-side wait and exit-code query, not only a
job-level process-list query.

------------------------------------------------------------------------

## 8. Consolidated A/B/C result matrix

  ----------------------------------------------------------------------------
  Observation            A                 B                 C
  ---------------------- ----------------- ----------------- -----------------
  Creator terminated at  Yes               Yes               Yes
  intended checkpoint                                        

  `CreateProcessW`       No call reached   Yes               Yes
  succeeded                                                  

  Worker PID observed    No                5416              13652

  `IsProcessInJob`       N/A               Yes               Yes
  returned success and                                       
  `TRUE`                                                     

  Worker process handle  No                No                Yes
  duplicated into                                            
  Supervisor                                                 

  Supervisor             Yes               Yes               Yes
  `TerminateJobObject`                                       
  returned success                                           

  Supervisor individual  N/A               Not available     `WAIT_OBJECT_0`
  worker wait                                                

  Supervisor individual  N/A               Not available     Success
  worker exit-code query                                     

  Worker exit code       N/A               Not available     `0xE001`
  observed                                                   

  Final job process-list 0                 0                 0
  count                                                      

  Creator exit code      `0xE100`          `0xE100`          `0xE100`

  Supervisor exit code   `0x00000000`      `0x00000000`      `0x00000000`
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Evidence interpretation and limitations

Keep the following evidence categories separate:

1.  **API return values and errors**
    -   `CreateProcessW` success/failure.
    -   `IsProcessInJob` return value and membership Boolean.
    -   `DuplicateHandle` result.
    -   `TerminateProcess` and `TerminateJobObject` results.
    -   `WaitForSingleObject` result.
    -   `GetExitCodeProcess` result.
2.  **Application checkpoint ordering**
    -   Which checkpoint Creator signalled.
    -   Whether Controller observed the checkpoint.
    -   Whether Creator was terminated after that observation.
3.  **Handle custody**
    -   A/B: no worker process handle transferred to Supervisor.
    -   C: worker process handle duplicated into Supervisor before
        Creator termination.
4.  **Job-level observation**
    -   Final `JOB_PROCESS_LIST count=0`.
5.  **Per-process observation**
    -   Available in C through the supervisor-side retained process
        handle.
    -   Not available in B because no individual worker process handle
        was transferred.

Important caveats:

-   A/B/C are application-controlled ordering tests. They do not
    reproduce termination while the OS is internally executing
    `CreateProcessW`.
-   A's absence of a `CREATE` log, together with the controller-observed
    pre-create checkpoint and termination, supports the conclusion that
    the worker creation call was not reached in that run.
-   B's `IsProcessInJob` observation confirms the worker was in the job
    at the time of the check. The final zero job count follows the later
    job termination; it is not an individual worker wait result.
-   C demonstrates use of the duplicated process handle after Creator
    termination. It does not by itself prove every possible
    process-creation/termination race or every handle-transfer failure
    mode.
-   Repeated `RETERMINATE` calls are not independent trials and should
    not be counted as separate confirmations.
-   Do not infer undocumented kernel sequencing from these logs.
-   The final job process-list count is a snapshot/query result.
    Describe it as such rather than overstating it as a complete proof
    about every possible process state.
-   D/E should remain separate timing/stress tests and must not be used
    as deterministic substitutes for A/B/C.

------------------------------------------------------------------------

## 10. Current status and next steps

### Completed

-   **A:** Valid pre-create checkpoint run completed.
-   **B:** Valid post-create/pre-transfer checkpoint run completed after
    fixing the missing B checkpoint.
-   **C:** Valid post-transfer checkpoint run completed, including a
    successful supervisor-side wait and exit-code query.
-   **Environment:** `winver` reports Windows 11 Pro, Version 26H2, OS
    Build 26300.9711.

### Not established

-   D/E timing/stress behavior has not been established as reliable
    evidence.
-   No A/B/C test demonstrates Creator termination inside the internal
    implementation of `CreateProcessW`.
-   B does not include an individual worker process wait or exit-code
    observation.
-   The logs shown here do not include an external process snapshot
    collected after the run; the controller's final line merely says to
    collect one with external tools if needed.

### Suggested handoff direction

The A/B/C evidence set is now collected. Preserve the source revision
and logs corresponding to these runs. The next work should follow the
existing investigation plan and the customer's actual question; do not
add D/E tests merely for completeness if they do not answer a specific
requirement.

When presenting results, state the environment as:

> Windows 11 Pro, Version 26H2, OS Build 26300.9711.

Use the scenario descriptions and limitations above to avoid claiming
more than the harness demonstrates.
