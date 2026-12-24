Session Attendance Change =
VAR CurrentDate =
    MAX('GL1 RO Attendance Mapping'[Session Date])

VAR PreviousDate =
    CALCULATE(
        MAX('GL1 RO Attendance Mapping'[Session Date]),
        FILTER(
            ALL('GL1 RO Attendance Mapping'[Session Date]),
            'GL1 RO Attendance Mapping'[Session Date] < CurrentDate
        )
    )

VAR PreviousAttended =
    CALCULATE(
        [Fix],
        FILTER(
            ALL('GL1 RO Attendance Mapping'[Session Date]),
            'GL1 RO Attendance Mapping'[Session Date] <= PreviousDate
        ),
        FILTER(
            ALL('GL1 RO Session Attendance unique'[Session Date]),
            'GL1 RO Session Attendance unique'[Session Date] <= PreviousDate
        )
    )

VAR PreviousNotAttended =
    [Total ROs] - COALESCE(PreviousAttended, 0)

RETURN
    IF(
        ISINSCOPE('GL1 RO Attendance Mapping'[Session Date])
            && NOT ISBLANK([Fix]),
        IF(
            ISBLANK(PreviousDate),
            0,
            PreviousNotAttended - [RO Not Attended]
        ),
        BLANK()
    )
