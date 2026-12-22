GL2 RO Session Invited Display =
IF(
    ISINSCOPE('GL2 RO Session Attendance'[Session Date]),
    IF(
        CALCULATE(
            COUNTROWS('GL2 RO Session Attendance'),
            'GL2 RO Session Attendance'[Invitation Status] = "Invited"
        ) > 0,
        "Yes",
        "No"
    ),
    BLANK()
)


GL2 RO Session Attended Display =
IF(
    ISINSCOPE('GL2 RO Session Attendance'[Session Date]),
    IF(
        CALCULATE(
            COUNTROWS('GL2 RO Session Attendance'),
            'GL2 RO Session Attendance'[Effective Attendance] = "Attended"
        ) > 0,
        "Yes",
        "No"
    ),
    BLANK()
)


GL2 RO Session Completion Contribution =
VAR CompletedTopics =
    CALCULATE(
        DISTINCTCOUNT('GL2 RO Session Attendance'[Topic]),
        'GL2 RO Session Attendance'[Effective Attendance] = "Attended",
        REMOVEFILTERS('GL2 RO Session Attendance'[Session Date])
    )
RETURN
    SWITCH(
        TRUE(),
        ISINSCOPE('GL2 RO Session Attendance'[Session Date]),
            BLANK(),
        ISINSCOPE('GL2 RO Session Attendance'[Topic]),
            IF(CompletedTopics > 0, 0.25, 0),
        ISINSCOPE('GL2 RO Session Attendance'[RO]),
            COALESCE(CompletedTopics, 0) * 0.25,
        BLANK()
    )
