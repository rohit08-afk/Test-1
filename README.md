Supplier Session Not Attended =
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
        ISINSCOPE('GL1 Webinar Measures'[Webinar Session])
            && SessionDate > TODAY(),
        BLANK(),
        COUNTROWS(
            EXCEPT(InvitedSuppliers, AttendedSuppliers)
        )
    )
