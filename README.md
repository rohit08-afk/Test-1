RO Not Attended =
VAR CurrentDate =
    MAX('GL1 RO Attendance Mapping'[Session Date])

VAR CumulativeAttended =
    CALCULATE(
        [RO Attended],
        FILTER(
            ALL('GL1 RO Attendance Mapping'[Session Date]),
            'GL1 RO Attendance Mapping'[Session Date] <= CurrentDate
        ),
        FILTER(
            ALL('GL1 RO Session Attendance unique'[Session Date]),
            'GL1 RO Session Attendance unique'[Session Date] <= CurrentDate
        )
    )

RETURN
    IF(
        ISINSCOPE('GL1 RO Attendance Mapping'[Session Date]),
        IF(
            CurrentDate > TODAY(),
            BLANK(),
            [Total ROs] - COALESCE(CumulativeAttended, 0)
        ),
        [Total ROs] - [RO Attended]
    )
