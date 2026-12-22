Sessions Completed =
VAR CurrentRO =
    'GL2 RO Attendance Mapping'[RO]
VAR CompletedTopics =
    COUNTROWS(
        SUMMARIZE(
            FILTER(
                ALL('GL2 RO Attendance Mapping'),
                'GL2 RO Attendance Mapping'[RO] = CurrentRO
                    && 'GL2 RO Attendance Mapping'[Attendance] = "Attended"
            ),
            'GL2 RO Attendance Mapping'[Topic]
        )
    )
RETURN
    COALESCE(CompletedTopics, 0) & "/4"
