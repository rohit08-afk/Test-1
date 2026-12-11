GL2 Actual Session Attendance =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT('GL2 RO Session Attendance'[RO]),
        'GL2 RO Session Attendance'[Attended] = "Attended"
    ),
    0
)

GL2 Matrix Attended =
IF(
    ISINSCOPE('GL2 RO Session Attendance'[Session Date]),
    [GL2 Actual Session Attendance],
    [GL2 ROs Attended]
)


GL2 Matrix Not Attended =
[GL2 Total ROs] - [GL2 Matrix Attended]


GL2 Matrix Not Attended =
[GL2 Total ROs] - [GL2 Matrix Attended]
