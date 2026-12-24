GL2 Matrix Not Attended =
VAR CurrentDate =
    MAX('GL2 RO Session Attendance'[Session Date])

VAR CumulativeAttended =
    CALCULATE(
        [GL2 ROs Attended],
        FILTER(
            ALL('GL2 RO Session Attendance'[Session Date]),
            'GL2 RO Session Attendance'[Session Date] <= CurrentDate
        )
    )

RETURN
    IF(
        ISINSCOPE('GL2 RO Session Attendance'[Session Date]),
        [GL2 Total ROs] - COALESCE(CumulativeAttended, 0),
        [GL2 Total ROs] - [GL2 ROs Attended]
    )
