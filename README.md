GL2 RO Onboarding Baseline =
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
    )
)
