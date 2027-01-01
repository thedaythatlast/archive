# Windows Process Custody: Controlled Partial-Creation Recovery Test

**Test date:** 2027-01-01 (as recorded in the investigation)  
**Reported OS:** Windows 11 Pro, version 26H2, build 26300.9711  
**Target not tested:** Windows 10 Home 22H2 x64  
**Test result:** `RECOVERY_OBSERVED` (controlled checkpoint only)

## Purpose

Investigate whether an independent Controller can recover workers already created and assigned to a Windows Job Object after their Creator is forcibly terminated during *partial pool initialization*, without creating or assigning any new workers during recovery.

This is **not** a test of termination inside `CreateProcessW` and **not** proof of an atomic Windows kernel custody guarantee.

Related Q&A: <https://learn.microsoft.com/en-us/answers/questions/6116450/can-a-pre-established-worker-pool-and-independent>

## Reproduction design

A single C++17 executable (`CustodyTest`) has three modes:

- **Controller (default):** Creates and retains a Job Object handle; launches Creator; waits for a checkpoint; queries Job membership; obtains worker process handles using `OpenProcess`; forcibly terminates Creator; calls `TerminateJobObject`; waits on retained worker handles; queries Job membership again.
- **Creator:** Inherits the Controller's Job handle and a checkpoint event handle. Creates exactly two workers with `PROC_THREAD_ATTRIBUTE_JOB_LIST`, `EXTENDED_STARTUPINFO_PRESENT`, and `CREATE_SUSPENDED`. Calls `IsProcessInJob` for each, signals the checkpoint, and waits indefinitely to be killed.
- **Worker:** Would sleep indefinitely if resumed; in this experiment, both workers remain suspended until Job termination.

The Controller is **not** itself a member of the worker Job. The Controller obtains verification handles **before** terminating Creator, by enumerating Job PIDs and opening those processes. Thus, the test does not establish recovery from an unknown or unenumerated process identity.

### Build and execution

Built using CMake/MSVC for x64 with C++17. User executed:

```powershell
PS C:\Users\nguyen\repro\build\Debug> ./custodytest
```

## Complete observed console output (verbatim)

```text
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\nguyen\repro\build\Debug> ./custodytest
CONTROLLER_STARTED_CREATOR pid=12696
WORKER_CREATED_SUSPENDED index=0 pid=1976 inJob=1
WORKER_CREATED_SUSPENDED index=1 pid=12424 inJob=1
CREATOR_CHECKPOINT_TWO pid=12696
CONTROLLER_CHECKPOINT_RECEIVED
BEFORE_CREATOR_KILL count=2
  pid=1976
  pid=12424
CONTROLLER_KILLING_CREATOR
CREATOR_EXIT_VERIFIED
AFTER_CREATOR_KILL count=2
  pid=1976
  pid=12424
CONTROLLER_TERMINATING_JOB
WORKER_EXIT_CHECK pid=1976 wait=0 getExitCode=1 exitCode=55
WORKER_EXIT_CHECK pid=12424 wait=0 getExitCode=1 exitCode=55
AFTER_JOB_TERMINATION count=0
RESULT=RECOVERY_OBSERVED
PS C:\Users\nguyen\repro\build\Debug>
```

## Interpretation

| Observation | Classification |
|---|---|
| Two workers created suspended and `IsProcessInJob` reported membership | PASS (observed) |
| Job PID query returned both workers before Creator termination | PASS (observed) |
| Creator termination was confirmed by a signaled Creator process handle | PASS (observed) |
| Both workers still appeared in the Job after Creator termination | PASS (observed) |
| `TerminateJobObject(job, 55)` returned success | PASS (observed) |
| Both worker handles became signaled (`wait=0`, `WAIT_OBJECT_0`) | PASS (observed) |
| `GetExitCodeProcess` succeeded for both (`getExitCode=1`), each returning `55` | PASS (observed) |
| Subsequent Job PID query returned zero entries | PASS (observed) |
| Creator killed while `CreateProcessW` was in progress | NOT TESTED |
| AppContainer isolation, descendant restrictions, admission/revocation | NOT TESTED |
| Windows 10 Home 22H2 x64 behavior | NOT TESTED |

**Narrow conclusion:** In this one controlled run on the reported Windows 11 environment, the Controller recovered two known, suspended, Job-associated workers after Creator termination. It did so without creating new workers or assigning new processes during recovery. Both retained worker handles were signaled, both exit codes were 55, and the subsequent Job process-ID query returned zero entries.

## Limitations and remaining question

1. The Creator was terminated **after** both `CreateProcessA` calls returned successfully and after the checkpoint event was signaled. The test did not interrupt an in-progress creation call.
2. The Controller enumerated workers and obtained process handles before killing Creator. The test does not establish whether an independent authority can discover and verify every worker if Creator dies before returning or reporting its identity.
3. Both workers remained suspended. No workload execution, workload gate, or revocation race was tested.
4. A successful controlled run is evidence of observed behavior, **not** a proof of all failure interleavings or a documented transactional Windows guarantee.
5. The OS is **Windows 11 Pro 26H2 build 26300.9711**, as reported by the user. Do not attribute this result to Windows 10 Home 22H2 x64.

**Question for further API-contract analysis:** Does the documented behavior of `PROC_THREAD_ATTRIBUTE_JOB_LIST` establish that a newly created process cannot exist outside the designated Job if its creator terminates *during* `CreateProcessW`, before the caller receives a process handle? If not, what independently enforceable mechanism closes that gap?

## Relevant Microsoft Learn documentation

- [UpdateProcThreadAttribute: `PROC_THREAD_ATTRIBUTE_JOB_LIST`](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-updateprocthreadattribute)
- [Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)
- [TerminateJobObject](https://learn.microsoft.com/en-us/windows/win32/api/jobapi2/nf-jobapi2-terminatejobobject)

**Suggested handoff instruction to another AI:** Analyze the documented guarantee separately from this observation. Do not mark interrupted-call custody as proven, and do not propose another large stress harness unless it isolates a genuinely new failure condition.
