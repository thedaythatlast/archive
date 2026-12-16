Here's a handoff you can paste into another AI. It includes our findings, the suspected mismatch between the OP's intentions and Microsoft Q&A, and instructions for drafting a response.

Task: Draft a Microsoft Q&A Response
Original discussion

GetKerningPairsW returns positive count with lpKernPair = NULL, but returns 0 and leaves buffer untouched on second call

Primary observation

The original post appears to be a software bug report submitted to Microsoft Q&A rather than a conventional technical question.

The OP provides:

A description of unexpected Windows GDI behavior.
Expected versus actual API behavior.
A complete C++ reproduction program.
Diagnostic information, including return values, buffer contents, and error codes.
Multiple affected font faces.

The OP does not clearly ask how to use the API or request programming assistance.

Their likely intention is to report a suspected Windows implementation defect and obtain Microsoft's attention.

The response should recognize this possibility rather than assume the OP needs troubleshooting advice.

Independent investigation

I independently reproduced the reported behavior on Windows x64.

Minimal reproduction
#include <windows.h>
#include <stdio.h>
#include <vector>

int main()
{
    HDC dc = CreateCompatibleDC(NULL);

    HFONT font = CreateFontW(
        32, 0, 0, 0, FW_NORMAL,
        0, 0, 0, DEFAULT_CHARSET,
        0, 0, 0, 0, L"Verdana Bold Italic"
    );

    HGDIOBJ old = SelectObject(dc, font);

    DWORD n = GetKerningPairsW(dc, 0, NULL);
    std::vector<KERNINGPAIR> pairs(n);

    DWORD m = n ? GetKerningPairsW(dc, n, pairs.data()) : 0;

    printf("Reported: %lu\n", n);
    printf("Delivered: %lu\n", m);

    SelectObject(dc, old);
    DeleteObject(font);
    DeleteDC(dc);
}


Output:

Reported: 43
Delivered: 0


Increasing the output buffer capacity by 999 entries did not change the result.

Other fonts, including Arial and Calibri, successfully returned kerning pairs using the same API pattern.

Additional findings

For Verdana Bold Italic:

GetKerningPairsA:
Reported: 0
Delivered: 0

GetKerningPairsW:
Reported: 43
Delivered: 0


Using GetFontData, I successfully retrieved the font's kern table.

Table size: 276 bytes
Subtables: 1
Format: 0
Kerning records: 43


The number of records in the font table matches the count reported by GetKerningPairsW.

This confirms that the count corresponds to actual kerning-table records.

However, it does not establish whether those glyph-based records can all be represented as Unicode character pairs.

Other affected fonts

The original reproduction identified:

Candara Light Regular: 10,920 reported, 0 delivered.
Candara Light Italic: 33 reported, 0 delivered.
Microsoft JhengHei UI Bold: 583 reported, 0 delivered.
Verdana Bold Italic: 43 reported, 0 delivered.
Technical assessment

The failure is reproducible and appears font-dependent.

Possible explanations include:

A GDI compatibility limitation involving certain font data.
Unexpected or unsupported font characteristics.
A defect in GetKerningPairsW or its underlying implementation.

The root cause has not been established.

Do not assert that Windows is defective or that the fonts are malformed.

Reporting channel

Microsoft's documentation identifies Windows Feedback Hub as a channel for reporting Windows bugs and unexpected behavior:

Send feedback to Microsoft with the Feedback Hub app

Microsoft Q&A is primarily intended for technical questions and troubleshooting.

The OP's submission resembles a formal defect report more than a request for programming guidance.

It may therefore be appropriate to suggest submitting the reproduction through Feedback Hub.

However:

Do not claim Microsoft Q&A categorically prohibits bug reports.
Do not guarantee that Feedback Hub submissions reach the relevant engineering team.
Do not suggest that submitting a report guarantees investigation or resolution.
Consider whether another officially documented reporting channel is more appropriate for Windows SDK or Win32 API defects.
Instructions for drafting the answer

Write a concise, professional response suitable for Microsoft Q&A.

The response should:

Acknowledge that the OP has supplied a detailed reproduction.
Mention that the reported inconsistency was independently reproduced using a much smaller C++ program.
State that the cause remains undetermined.
Recognize that the post appears intended as a defect report rather than a request for programming assistance.
Explain that Microsoft Q&A is not necessarily the most suitable channel for formal Windows bug reporting.
Recommend an appropriate official Microsoft reporting channel, with a documentation link.
Avoid unnecessary troubleshooting suggestions or speculative explanations.
Important tone considerations
Do not patronize the OP.
Do not imply that they used the API incorrectly.
Do not dismiss the reported behavior.
Do not pretend to represent Microsoft engineering.
Do not promise that Microsoft will fix or investigate the issue.
Keep the response focused on helping the OP get their report to the appropriate destination.

Desired outcome: A helpful Microsoft Q&A answer that acknowledges the reproducible behavior and redirects the apparent bug report appropriately, without attempting to solve an implementation issue whose root cause remains unknown.

I deliberately kept the technical evidence separate from the reporting-channel recommendation. That should help the other AI avoid turning your response into yet another lengthy troubleshooting session.
