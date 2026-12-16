# GetKerningPairsW investigation — Updated handoff (December 16, 2026)

## 1. Objective

Investigate a reproducible `GetKerningPairsW` failure on Windows x64.



Determine whether the failure originates from:

- Windows GDI / Win32k implementation.
- Font-specific compatibility or font-table handling.
- Incorrect application usage.

Do not prematurely classify this as a Windows bug or a font bug.



Original Microsoft Q&A report:



[https://learn.microsoft.com/en-us/answers/questions/6104110/getkerningpairsw-returns-positive-count-with-lpker](https://learn.microsoft.com/en-us/answers/questions/6104110/getkerningpairsw-returns-positive-count-with-lpker)

## 2. Reproduction results

The test program scans installed font families and their enumerated styles.



Four reported failures:

| Family                | Style       | Reported | Delivered | Written |
| --------------------- | ----------- | -------- | --------- | ------- |
| Candara Light         | Regular     | 10920    | 0         | 0       |
| Candara Light         | Italic      | 33       | 0         | 0       |
| Microsoft JhengHei UI | Bold        | 583      | 0         | 0       |
| Verdana               | Bold Italic | 43       | 0         | 0       |

All four have nonzero `kern` and `GPOS` table sizes.



The application performs the following operations for each face:

1. Create a font using `CreateFontIndirectW`.
2. Select it into the device context.
3. Check the actual selected family using `GetTextFaceW`.
4. Query pair count using `GetKerningPairsW(hdc, 0, NULL)`.
5. Immediately retrieve pairs using `GetKerningPairsW(hdc, reported, buffer)`.
6. Check the return value, last error and buffer contents.
7. Query `kern` and `GPOS` table sizes using `GetFontData`.

The buffer is initialized with `0xEE`.



Important program behavior:

- Without arguments, it scans all installed families and prints only mismatches.
- With family-name arguments, it tests the installed faces of those families and prints all results, including successful ones.
- It does not directly select an individual style from the command line.

Example:



`KernPairsInstalled.exe "Verdana"`



This can help isolate the Verdana family without changing the source code.

## 3. GDI32 boundary

We established that:



`gdi32!GetKerningPairsW`



forwards to:



`gdi32full!GetKerningPairsW`



The relevant wrapper disassembly:
```wasm
gdi32full!GetKerningPairsW:
sub rsp,28h
test edx,edx
je   gdi32full!GetKerningPairsW+0x18
add rsp,28h
jmp  qword ptr [gdi32full!_imp_NtGdiGetKerningPairs]
```

For nonzero pair counts, the wrapper forwards the request to the native GDI function.



We previously verified the failing 43-pair request at the exported API boundary. The buffer remained untouched and the API returned zero.

## 4. Native syscall boundary

We successfully intercepted:



`win32u!NtGdiGetKerningPairs`



Disassembly:
```
win32u!NtGdiGetKerningPairs:
mov r10,rcx
mov eax,12CFh
test byte ptr [SharedUserData+0x308],1
jne ...
syscall
ret
```

The actual syscall instruction is at:



`win32u!NtGdiGetKerningPairs+0x12`



The instruction immediately after it is:



`win32u!NtGdiGetKerningPairs+0x14`

## 5. Important discovery: distinguish the count query from retrieval

During earlier debugging, we observed:
```
EAX = 0x38C
```

This initially appeared inconsistent with the reported failure.



We subsequently inspected the registers after returning from that invocation:
```
RDX = 0
```

That was the count-query invocation, not the failing retrieval invocation.



The count query therefore returned 908 in that particular call.



We then established a conditional breakpoint to catch the actual retrieval request:
```css
bp 00007ffe`a31a6cc2 "j (@rdx == 0x2b) '' 'gc'"
```

The breakpoint triggered with:
```ini
RCX = 0000000010010e4f
RDX = 000000000000002b
R8  = 0000027af122e310
R9  = 0000000000000060
```

This is the 43-pair retrieval request:

- RCX: HDC
- RDX: capacity, 43
- R8: output buffer
- R9: additional argument

We executed exactly one instruction:
```
t
```

Execution advanced from the syscall instruction to the following `ret`.



Immediately afterward:
```
EAX = 0
```

And:
```ini
LastErrorValue  = 0
LastStatusValue = c0150008
```

This confirms that the native service returns zero for the verified 43-pair retrieval.



The `0x38C` observation was not contradictory. It belonged to the separate count-query call.

## 6. TEB LastStatusValue investigation

We discovered an interesting change in the TEB.



At the initial debugger break:
```yaml
LastErrorValue: 187
LastStatusValue: 0
```

After the application-level retrieval call returned:
```yaml
LastErrorValue: 0
LastStatusValue: c0150008
```

WinDbg decoded the status:
```
!error c0150008
```

Result:
```
(NTSTATUS) 0xc0150008
The requested lookup key was not found in any active activation context.
```

This is an SxS (Side-by-Side) activation-context status.



We subsequently observed the same status immediately after executing the verified 43-pair syscall.



However, there is still an important gap:



**We have not inspected LastStatusValue immediately before the same syscall.**



The initial TEB baseline was recorded before the program performed its font enumeration, creation, selection and other GDI operations.



Consequently, another operation before the failing syscall could have changed the status.



We cannot yet attribute `0xC0150008` specifically to `NtGdiGetKerningPairs`.

## 7. Current debugger state

At the last observation:
```ini
RIP = win32u!NtGdiGetKerningPairs+0x14
```

We had just executed the syscall instruction.



The result:
```ini
EAX = 0
LastStatusValue = c0150008
```

Breakpoint configuration previously showed:
```yaml
0: KernPairsInstalled!testFace+0x2d1
1: win32u!NtGdiGetKerningPairs+0x12
   "j (@rdx == 0x2b) '' 'gc'"
```

Breakpoint 0 was subsequently removed:
```
bc 0
```

Breakpoint 1 remains the conditional syscall breakpoint.

## 8. Exact next experiment

**Compare LastStatusValue immediately before and after the same failing native syscall.**



This is the next task. Do not jump to kernel debugging or font-table investigation yet.



Restart the process under WinDbg.



At the initial debugger break, clear existing breakpoints:
```
bc *
```

Set a conditional breakpoint on the syscall instruction:
```css
bu win32u!NtGdiGetKerningPairs+0x12 "j (@rdx == 0x2b) '' 'gc'"
```

Continue:
```
g
```

When the breakpoint catches the 43-pair retrieval request, first inspect:
```
!teb
```

This records LastStatusValue immediately BEFORE the syscall.



Then execute exactly one instruction:
```
t
```

Inspect again:
```
r eax
!teb
```

This records the return value and LastStatusValue immediately AFTER the syscall.



Compare the two observations.



Possible outcomes:

- **Status changes from another value to `c0150008`:** Strong evidence that the status change is associated with execution of this native call.
- **Status is already `c0150008` before the syscall:** The status could have originated from an earlier operation.
- **Status remains unchanged at zero:** The earlier status observation needs further investigation.

Even the first outcome does not prove which internal component wrote the TEB field.

## 9. Kernel debugging limitations

The previous debugging session was user-mode only.



`lm m win32k*` returned no modules.



Therefore, we have not inspected kernel-mode Win32k execution.



Kernel debugging may eventually be necessary, but it is not the immediate next step.

## 10. Current conclusions

| Question                                            | Status              |
| --------------------------------------------------- | ------------------- |
| Reproducible failure                                | Confirmed           |
| Multiple affected font faces                        | Confirmed, four     |
| Output buffer untouched                             | Confirmed           |
| Count query returns positive count                  | Confirmed           |
| GDI32 forwards retrieval request                    | Confirmed           |
| win32u receives correct 43-pair request             | Confirmed           |
| Native service returns zero for that request        | Confirmed           |
| LastStatusValue is c0150008 after syscall           | Confirmed           |
| LastStatusValue changes specifically during syscall | Not yet established |
| SxS status causes the failure                       | Unknown             |
| Kernel-mode Win32k is responsible                   | Not established     |
| Windows implementation defect                       | Not established     |

## Working preferences

- One experiment at a time.
- Give exact WinDbg commands.
- Wait for actual output before proposing the next experiment.
- Keep explanations short and practical.
- No Visual Studio or CMake setup instructions.
- Don't ask questions already answered by the source code.
- Don't assume the problem is isolated to Verdana.
- Don't mistake the count-query invocation for the failing retrieval invocation.
- Don't prematurely declare a Windows bug.
- Preserve the distinction between observed facts and hypotheses.

**Immediate objective for the next thread:** Capture TEB.LastStatusValue immediately before and immediately after the same verified 43-pair `NtGdiGetKerningPairs` invocation.
