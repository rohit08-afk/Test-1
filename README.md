Supplier Session Detail Filter =
VAR SelectedMetric =
    SELECTEDVALUE('Supplier Session Metrics'[Metric])

RETURN
    SWITCH(
        SelectedMetric,
        "Suppliers Invited",
            IF([Supplier Session Invited] > 0, 1, 0),
        "Attended",
            IF([Supplier Session Attended] > 0, 1, 0),
        "Not Attended",
            IF([Supplier Session Not Attended] > 0, 1, 0),
        "High Not Attended",
            IF([Supplier Session High Not Attended] > 0, 1, 0),
        "Medium Not Attended",
            IF([Supplier Session Medium Not Attended] > 0, 1, 0),
        "Suppliers in Scope", 1,
        "Attendance Rate", 1,
        "Weekly Change", 1,
        0
    )
