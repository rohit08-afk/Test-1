Supplier Session Drillthrough Value =
VAR CurrentPersona =
    SELECTEDVALUE(
        'GL1 Supplier Webinar Persona Mapping'[Persona]
    )

VAR CurrentWebinarType =
    SELECTEDVALUE(
        'GL1 Webinar Measures'[Webinar Type]
    )

VAR IsSessionLevel =
    ISINSCOPE('GL1 Webinar Measures'[Webinar Session])

VAR ValidCombination =
    SWITCH(
        TRUE(),

        CurrentPersona = "Materials"
            && CurrentWebinarType = "Materials", TRUE(),

        CurrentPersona = "Services"
            && CurrentWebinarType = "Services", TRUE(),

        CurrentPersona = "Beeline - Identity Creation"
            && CurrentWebinarType = "Services", TRUE(),

        CurrentPersona = "Beeline - Consulting/MSP (/CS)"
            && CurrentWebinarType = "Beeline", TRUE(),

        FALSE()
    )

RETURN
IF(
    IsSessionLevel && NOT(ValidCombination),
    BLANK(),
    SWITCH(
        SELECTEDVALUE('Supplier Session Metrics'[Metric]),
        "Suppliers Invited", [Supplier Session Invited],
        "Attended", [Supplier Session Attended],
        "Not Attended", [Supplier Session Not Attended],
        "Attendance Rate", [Webinar Attendance Rate],
        "High Not Attended", [Supplier Session High Not Attended],
        "Medium Not Attended", [Supplier Session Medium Not Attended],
        "Weekly Change", [Supplier Session Weekly Change Count],
        BLANK()
    )
)
