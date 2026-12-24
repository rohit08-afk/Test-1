RO Not Attended =
VAR CurrentDate =
    MAX('GL1 RO Attendance Mapping'[Session Date])

VAR CumulativeAttended =
    CALCULATE(
        [Fix],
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
        ISBLANK([Fix]),
        BLANK(),
        IF(
            ISINSCOPE('GL1 RO Attendance Mapping'[Session Date]),
            [Total ROs] - COALESCE(CumulativeAttended, 0),
            [Total ROs] - [Fix]
        )
    )



    GL2 Session Attendance Change =
VAR CurrentDate =
    MAX('GL2 RO Session Attendance'[Session Date])

VAR PreviousDate =
    CALCULATE(
        MAX('GL2 RO Session Attendance'[Session Date]),
        ALL('GL2 RO Session Attendance'[Session Date]),
        'GL2 RO Session Attendance'[Session Date] < CurrentDate
    )

VAR PreviousNotAttended =
    CALCULATE(
        [GL2 Matrix Not Attended],
        ALL('GL2 RO Session Attendance'[Session Date]),
        'GL2 RO Session Attendance'[Session Date] = PreviousDate
    )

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


    Session Attendance Change =
VAR CurrentDate =
    MAX('GL1 RO Attendance Mapping'[Session Date])

VAR PreviousDate =
    CALCULATE(
        MAX('GL1 RO Attendance Mapping'[Session Date]),
        ALL('GL1 RO Attendance Mapping'[Session Date]),
        'GL1 RO Attendance Mapping'[Session Date] < CurrentDate
    )

VAR PreviousNotAttended =
    CALCULATE(
        [RO Not Attended],
        ALL('GL1 RO Attendance Mapping'[Session Date]),
        'GL1 RO Attendance Mapping'[Session Date] = PreviousDate
    )

RETURN
    IF(
        ISINSCOPE('GL1 RO Attendance Mapping'[Session Date])
            && NOT ISBLANK([RO Not Attended]),
        IF(
            ISBLANK(PreviousDate),
            0,
            PreviousNotAttended - [RO Not Attended]
        ),
        BLANK()
    )
