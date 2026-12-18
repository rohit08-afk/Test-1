Sessions Completed =
VAR CurrentRO =
    'GL1 RO Attendance Mapping'[RO]
VAR CompletedTopics =
    COUNTROWS(
        SUMMARIZE(
            FILTER(
                ALL('GL1 RO Attendance Mapping'),
                'GL1 RO Attendance Mapping'[RO] = CurrentRO
                    && 'GL1 RO Attendance Mapping'[Attendance] = "Attended"
            ),
            'GL1 RO Attendance Mapping'[Topic]
        )
    )
RETURN
    COALESCE(CompletedTopics, 0) & "/4"
