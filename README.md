Supplier Detail Attendance Status =
VAR SessionDate =
    SELECTEDVALUE('GL1 Webinar Measures'[Webinar Date])

VAR AttendedRows =
    CALCULATE(
        COUNTROWS('GL1 Webinar Measures'),
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    )

RETURN
    SWITCH(
        TRUE(),
        COUNTROWS('GL1 Webinar Measures') = 0, BLANK(),
        AttendedRows > 0, "Attended",
        SessionDate > TODAY(), "Upcoming",
        "Not Attended"
    )
