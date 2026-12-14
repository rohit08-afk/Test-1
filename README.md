Supplier Session Attended =
VAR InvitedSuppliers =
    CALCULATETABLE(
        VALUES('GL1 Webinar Measures'[Supplier Name]),
        'GL1 Webinar Measures'[Invited Status] = "Invited"
    )

VAR AttendedSuppliers =
    CALCULATETABLE(
        VALUES('GL1 Webinar Measures'[Supplier Name]),
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    )

VAR SessionDate =
    SELECTEDVALUE('GL1 Webinar Measures'[Webinar Date])

RETURN
    IF(
        ISINSCOPE('GL1 Webinar Measures'[Webinar Session]),
        IF(
            SessionDate > TODAY(),
            BLANK(),
            COUNTROWS(AttendedSuppliers)
        ),
        COUNTROWS(
            INTERSECT(InvitedSuppliers, AttendedSuppliers)
        )
    )


Supplier Session High Not Attended =
CALCULATE(
    [Supplier Session Not Attended],
    KEEPFILTERS(
        'GL1 Webinar Measures'[Comms Priority] = "High"
    )
)


Supplier Session Medium Not Attended =
CALCULATE(
    [Supplier Session Not Attended],
    KEEPFILTERS(
        'GL1 Webinar Measures'[Comms Priority] = "Medium"
    )
)

Webinar Attendance Rate =
[Attendance Rate]


Supplier Session Weekly Change Count =
VAR CurrentDate =
    SELECTEDVALUE('GL1 Webinar Measures'[Webinar Date])

VAR PreviousDate =
    CALCULATE(
        MAX('GL1 Webinar Measures'[Webinar Date]),
        REMOVEFILTERS(
            'GL1 Webinar Measures'[Webinar Session],
            'GL1 Webinar Measures'[Webinar Date]
        ),
        'GL1 Webinar Measures'[Webinar Date] < CurrentDate
    )

VAR CurrentAttended =
    CALCULATE(
        DISTINCTCOUNT('GL1 Webinar Measures'[Supplier Name]),
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    )

VAR PreviousAttended =
    CALCULATE(
        DISTINCTCOUNT('GL1 Webinar Measures'[Supplier Name]),
        REMOVEFILTERS(
            'GL1 Webinar Measures'[Webinar Session],
            'GL1 Webinar Measures'[Webinar Date]
        ),
        'GL1 Webinar Measures'[Webinar Date] = PreviousDate,
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    )

RETURN
    IF(
        ISINSCOPE('GL1 Webinar Measures'[Webinar Session])
            && NOT ISBLANK(CurrentDate)
            && CurrentDate <= TODAY(),
        IF(
            ISBLANK(PreviousDate),
            0,
            COALESCE(CurrentAttended, 0)
                - COALESCE(PreviousAttended, 0)
        ),
        BLANK()
    )


    Attendance Rate =
VAR SessionDate =
    SELECTEDVALUE('GL1 Webinar Measures'[Webinar Date])

RETURN
    IF(
        ISINSCOPE('GL1 Webinar Measures'[Webinar Session])
            && SessionDate > TODAY(),
        BLANK(),
        DIVIDE(
            [Supplier Session Attended],
            [Supplier Session Invited],
            0
        )
    )
