GL2 RO Onboarding Dec 7 =
CALCULATE(
    DISTINCTCOUNT(
        'GL2 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL2 - RO Onboarding',
        'GL2 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Sep 3_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Dec-7_Onboarding] = "Attended"
    )
)


GL2 RO Onboarding Dec 9 =
CALCULATE(
    DISTINCTCOUNT(
        'GL2 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL2 - RO Onboarding',
        'GL2 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Sep 3_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Dec-7_Onboarding] = "Attended"
        ||
        'GL2 - RO Onboarding'[Dec 9_Onboarding] = "Attended"
    )
)


GL2 RO Onboarding Dec 11 =
IF(
    COUNTROWS(
        FILTER(
            'GL2 - RO Onboarding',
            NOT ISBLANK(
                'GL2 - RO Onboarding'[Dec 11_Onboarding]
            )
        )
    ) > 0,
    CALCULATE(
        DISTINCTCOUNT(
            'GL2 - RO Onboarding'[Relationship owner mail address]
        ),
        FILTER(
            'GL2 - RO Onboarding',
            'GL2 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
            ||
            'GL2 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
            ||
            'GL2 - RO Onboarding'[Sep 3_Onboarding] = "Attended"
            ||
            'GL2 - RO Onboarding'[Dec-7_Onboarding] = "Attended"
            ||
            'GL2 - RO Onboarding'[Dec 9_Onboarding] = "Attended"
            ||
            'GL2 - RO Onboarding'[Dec 11_Onboarding] = "Attended"
        )
    ),
    BLANK()
)


GL2 RO Onboarding Total Invited =
DISTINCTCOUNT(
    'GL2 - RO Onboarding'[Relationship owner mail address]
)

