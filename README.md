GL2 RO Onboarding Total Attended =
CALCULATE(
    DISTINCTCOUNT(
        'GL2 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL2 - RO Onboarding',
        'GL2 - RO Onboarding'[Dec -7_Onboarding] = "Attended"
        || 'GL2 - RO Onboarding'[Dec 9_Onboarding] = "Attended"
        || 'GL2 - RO Onboarding'[Dec 11_Onboarding] = "Attended"
        || 'GL2 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
        || 'GL2 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
        || 'GL2 - RO Onboarding'[Third GL1 Session] = "Attended"
    )
)
