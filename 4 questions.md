Option Explicit

Private nextRun As Date
Private timerRunning As Boolean
Private intervalSeconds As Long
Private executionCount As Long

' Start the timer with a default interval of 1 second.
Public Sub StartTimer()

    StartTimerWithInterval 1

End Sub

' Start with a configurable interval (1 to 5 seconds).
Public Sub StartTimerWithInterval(ByVal seconds As Long)

    If seconds < 1 Or seconds > 5 Then
        MsgBox "Interval must be between 1 and 5 seconds."
        Exit Sub
    End If

    ' Cancel any existing timer first.
    StopTimer

    intervalSeconds = seconds
    executionCount = 0
    timerRunning = True

    Application.ScreenUpdating = True

    ScheduleNextRun

End Sub

' Called repeatedly by Application.OnTime.
Public Sub TimerTick()

    If Not timerRunning Then Exit Sub

    Application.ScreenUpdating = True

    executionCount = executionCount + 1

    ' Update cell A1.
    ThisWorkbook.Worksheets(1).Range("A1").Value = _
        "Tick: " & executionCount & _
        " | " & Format(Now, "hh:nn:ss")

    ' Schedule the next execution.
    ScheduleNextRun

End Sub

' Schedule the next tick.
Private Sub ScheduleNextRun()

    If Not timerRunning Then Exit Sub

    nextRun = DateAdd("s", intervalSeconds, Now)

    Application.OnTime _
        EarliestTime:=nextRun, _
        Procedure:="'" & ThisWorkbook.Name & "'!TimerTick", _
        Schedule:=True

End Sub

' Stop the timer and cancel the scheduled execution.
Public Sub StopTimer()

    If timerRunning Then

        timerRunning = False

        On Error Resume Next

        Application.OnTime _
            EarliestTime:=nextRun, _
            Procedure:="'" & ThisWorkbook.Name & "'!TimerTick", _
            Schedule:=False

        On Error GoTo 0

    End If

    Application.ScreenUpdating = True

End Sub

