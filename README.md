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

RETURN
    IF(
        ISINSCOPE('GL1 Webinar Measures'[Webinar Session]),
        COUNTROWS(AttendedSuppliers),
        COUNTROWS(
            INTERSECT(InvitedSuppliers, AttendedSuppliers)
        )
    )
