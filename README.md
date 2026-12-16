RO Session Drillthrough Value =
SWITCH(
    SELECTEDVALUE('RO Session Metrics'[Metric]),
    "Total ROs", [Total ROs],
    "Invited", [Session RO Invited],
    "Attended", [Fix],
    "Not Attended",
        IF(
            ISBLANK([Fix]),
            BLANK(),
            [Total ROs] - [Fix]
        ),
    "Change vs Previous Session (Count)",
        IF(
            ISBLANK([Fix]),
            BLANK(),
            [Session Attendance Change]
        ),
    BLANK()
)
