GL1 RO CFM Validation =
IF(
    COUNTROWS('GL1 - Supplier Integration Register') > 0,
    1,
    0
)


GL1 RO Attended Sessions =
VAR Sessions =
    UNION(
        ROW(
            "Session", "Aug 7",
            "Status", SELECTEDVALUE(
                'GL1 - RO Onboarding'[Aug 7_Onboarding]
            )
        ),
        ROW(
            "Session", "Aug 11",
            "Status", SELECTEDVALUE(
                'GL1 - RO Onboarding'[Aug 11_Onboarding]
            )
        ),
        ROW(
            "Session", "Sep 3",
            "Status", SELECTEDVALUE(
                'GL1 - RO Onboarding'[Sep 3_Onboarding]
            )
        )
    )
VAR AttendedSessions =
    CONCATENATEX(
        FILTER(Sessions, [Status] = "Attended"),
        [Session],
        ", "
    )
RETURN
    COALESCE(AttendedSessions, "None")


    
