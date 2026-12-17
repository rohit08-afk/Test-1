GL2 RO Attended Sessions =
VAR Sessions =
    UNION(
        ROW("Session", "Aug 7 (GL1)",
            "Status", CALCULATE(COUNTROWS('GL2 - RO Onboarding'),
                'GL2 - RO Onboarding'[Aug 7_Onboarding] = "Attended")),
        ROW("Session", "Aug 11 (GL1)",
            "Status", CALCULATE(COUNTROWS('GL2 - RO Onboarding'),
                'GL2 - RO Onboarding'[Aug 11_Onboarding] = "Attended")),
        ROW("Session", "Sep 3 (GL1)",
            "Status", CALCULATE(COUNTROWS('GL2 - RO Onboarding'),
                'GL2 - RO Onboarding'[Sep 3_Onboarding] = "Attended")),
        ROW("Session", "Dec 7 (GL2)",
            "Status", CALCULATE(COUNTROWS('GL2 - RO Onboarding'),
                'GL2 - RO Onboarding'[Dec -7_Onboarding] = "Attended")),
        ROW("Session", "Dec 9 (GL2)",
            "Status", CALCULATE(COUNTROWS('GL2 - RO Onboarding'),
                'GL2 - RO Onboarding'[Dec 9_Onboarding] = "Attended")),
        ROW("Session", "Dec 11 (GL2)",
            "Status", CALCULATE(COUNTROWS('GL2 - RO Onboarding'),
                'GL2 - RO Onboarding'[Dec 11_Onboarding] = "Attended"))
    )
RETURN
    COALESCE(
        CONCATENATEX(
            FILTER(Sessions, [Status] > 0),
            [Session],
            ", "
        ),
        "None"
    )
