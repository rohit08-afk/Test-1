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

VAR CurrentCount =
    [GL2 Matrix Not Attended]

VAR PreviousCount =
    CALCULATE(
        [GL2 Matrix Not Attended],
        REMOVEFILTERS('GL2 RO Session Attendance'[Session Date]),
        'GL2 RO Session Attendance'[Session Date] = PreviousDate
    )

RETURN
    IF(
        ISINSCOPE('GL2 RO Session Attendance'[Session Date])
            && NOT ISBLANK(CurrentCount),
        IF(
            ISBLANK(PreviousDate),
            0,
            PreviousCount - CurrentCount
        ),
        BLANK()
    )
