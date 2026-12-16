GL2 Actual Session Attendance =
VAR HasData =
    CALCULATE(
        COUNTROWS('GL2 RO Session Attendance'),
        'GL2 RO Session Attendance'[Attendance]
            IN {"Attended", "Not Attended"}
    )
RETURN
    IF(
        HasData > 0,
        COALESCE(
            CALCULATE(
                DISTINCTCOUNT('GL2 RO Session Attendance'[RO]),
                'GL2 RO Session Attendance'[Attendance] = "Attended"
            ),
            0
        ),
        BLANK()
    )
