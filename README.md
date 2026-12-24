GL2 Session Attendance Change =
VAR CurrentDate =
    MAX('GL2 RO Session Attendance'[Session Date])

VAR PreviousDate =
    CALCULATE(
        MAX('GL2 RO Session Attendance'[Session Date]),
        FILTER(
            ALL('GL2 RO Session Attendance'[Session Date]),
            'GL2 RO Session Attendance'[Session Date] < CurrentDate
        )
    )

VAR PreviousAttended =
    CALCULATE(
        DISTINCTCOUNT('GL2 RO Session Attendance'[RO]),
        FILTER(
            ALL('GL2 RO Session Attendance'[Session Date]),
            'GL2 RO Session Attendance'[Session Date] <= PreviousDate
        ),
        'GL2 RO Session Attendance'[Effective Attendance] = "Attended"
    )

VAR PreviousNotAttended =
    [GL2 Total ROs] - COALESCE(PreviousAttended, 0)

RETURN
    IF(
        ISINSCOPE('GL2 RO Session Attendance'[Session Date])
            && NOT ISBLANK([GL2 Matrix Not Attended]),
        IF(
            ISBLANK(PreviousDate),
            0,
            PreviousNotAttended - [GL2 Matrix Not Attended]
        ),
        BLANK()
    )
