Supplier Session Detail Filter =
VAR SelectedMetric =
    SELECTEDVALUE('Supplier Session Metrics'[Metric])

VAR Invited =
    CALCULATE(
        [Supplier Session Invited],
        ALLSELECTED('GL1 Webinar Measures'[Webinar Session])
    )

VAR Attended =
    CALCULATE(
        [Supplier Session Attended],
        ALLSELECTED('GL1 Webinar Measures'[Webinar Session])
    )

VAR NotAttended =
    CALCULATE(
        [Supplier Session Not Attended],
        ALLSELECTED('GL1 Webinar Measures'[Webinar Session])
    )

VAR HighNotAttended =
    CALCULATE(
        [Supplier Session High Not Attended],
        ALLSELECTED('GL1 Webinar Measures'[Webinar Session])
    )

VAR MediumNotAttended =
    CALCULATE(
        [Supplier Session Medium Not Attended],
        ALLSELECTED('GL1 Webinar Measures'[Webinar Session])
    )

RETURN
    SWITCH(
        SelectedMetric,
        "Suppliers Invited", IF(Invited > 0, 1, 0),
        "Attended", IF(Attended > 0, 1, 0),
        "Not Attended", IF(NotAttended > 0, 1, 0),
        "High Not Attended", IF(HighNotAttended > 0, 1, 0),
        "Medium Not Attended", IF(MediumNotAttended > 0, 1, 0),
        "Suppliers in Scope", 1,
        "Attendance Rate", 1,
        "Weekly Change", 1,
        0
    )
