RO Drillthrough Row Filter =
VAR SelectedMetric =
    SELECTEDVALUE(
        'Category - RO Drillthrough Metrics'[Metric]
    )

VAR CurrentRO =
    COALESCE(
        SELECTEDVALUE('GL1 RO CFM Display'[RO]),
        SELECTEDVALUE('GL1 RO Attendance Mapping'[RO])
    )

VAR IsInCategory =
    CALCULATE(
        COUNTROWS('GL1 RO Attendance Mapping'),
        KEEPFILTERS(
            TREATAS(
                {CurrentRO},
                'GL1 RO Attendance Mapping'[RO]
            )
        )
    ) > 0

VAR IsInvited =
    CALCULATE(
        MAX('GL1 RO Session Attendance unique'[Invited]),
        TREATAS(
            {CurrentRO},
            'GL1 RO Session Attendance unique'[RO]
        )
    )

VAR IsAttended =
    CALCULATE(
        MAX('GL1 RO Session Attendance unique'[Attended]),
        TREATAS(
            {CurrentRO},
            'GL1 RO Session Attendance unique'[RO]
        )
    )

RETURN
IF(
    ISBLANK(CurrentRO) || NOT IsInCategory,
    0,
    SWITCH(
        SelectedMetric,
        "Total ROs", 1,
        "RO Invited", IF(IsInvited = 1, 1, 0),
        "Attended", IF(IsAttended = 1, 1, 0),
        "Not Attended", IF(COALESCE(IsAttended, 0) = 0, 1, 0),
        "Remaining %", IF(COALESCE(IsAttended, 0) = 0, 1, 0),
        0
    )
)
