Supplier Session Attended =
VAR InvitedSuppliers =
    CALCULATETABLE(
        VALUES('GL1 Webinar Measures'[Supplier Name]),
        REMOVEFILTERS('GL1 Webinar Measures'[Attendance Status]),
        'GL1 Webinar Measures'[Invited Status] = "Invited"
    )

VAR AttendedSuppliers =
    CALCULATETABLE(
        VALUES('GL1 Webinar Measures'[Supplier Name]),
        REMOVEFILTERS('GL1 Webinar Measures'[Invited Status]),
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    )

RETURN
    COUNTROWS(
        INTERSECT(InvitedSuppliers, AttendedSuppliers)
    )
