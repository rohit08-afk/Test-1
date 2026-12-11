GL2 Total ROs =
DISTINCTCOUNT(
    'GL2 RO Session Attendance'[RO]
)

GL2 ROs Attended =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT('GL2 RO Session Attendance'[RO]),
        'GL2 RO Session Attendance'[Effective Attendance] = "Attended"
    ),
    0
)


GL2 ROs No Attendance =
[GL2 Total ROs] - [GL2 ROs Attended]

GL2 Overall Completion =
VAR CompletedROs =
    FILTER(
        VALUES('GL2 RO Session Attendance'[RO]),
        CALCULATE(
            DISTINCTCOUNT('GL2 RO Session Attendance'[Topic]),
            'GL2 RO Session Attendance'[Effective Attendance] = "Attended",
            REMOVEFILTERS('GL2 RO Session Attendance'[Topic])
        ) = 2
    )
RETURN
    DIVIDE(
        COUNTROWS(CompletedROs),
        [GL2 Total ROs],
        0
    )
