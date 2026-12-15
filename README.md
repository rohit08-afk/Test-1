GL2 RO Onboarding Total Attended =
CALCULATE(
    DISTINCTCOUNT(
        'RO Onboarding_GL2'[Relationship owner mail address]
    ),
    FILTER(
        'RO Onboarding_GL2',
        'RO Onboarding_GL2'[Dec -7_Onboarding] = "Attended"
        || 'RO Onboarding_GL2'[Dec 9_Onboarding] = "Attended"
        || 'RO Onboarding_GL2'[Dec 11_Onboarding] = "Attended"
        || 'RO Onboarding_GL2'[Aug 7_Onboarding] = "Attended"
        || 'RO Onboarding_GL2'[Aug 11_Onboarding] = "Attended"
        || 'RO Onboarding_GL2'[Third GL1 Session] = "Attended"
    )
)
