GL1 RO Onboarding Aug 7 =
CALCULATE(
    DISTINCTCOUNT(
        'GL1 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL1 - RO Onboarding',
        'GL1 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
    )
)


GL1 RO Onboarding Aug 11 =
CALCULATE(
    DISTINCTCOUNT(
        'GL1 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL1 - RO Onboarding',
        'GL1 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
    )
)



GL1 RO Onboarding Sep 3 =
CALCULATE(
    DISTINCTCOUNT(
        'GL1 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL1 - RO Onboarding',
        'GL1 - RO Onboarding'[Sep 3_Onboarding] = "Attended"
    )
)


GL1 RO Onboarding Baseline =
CALCULATE(
    DISTINCTCOUNT(
        'GL1 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL1 - RO Onboarding',
        'GL1 - RO Onboarding'[Dec 7_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Dec 9_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Dec 11_Onboarding] = "Attended"
    )
)

GL1 RO Onboarding Total Invited =
DISTINCTCOUNT(
    'GL1 - RO Onboarding'[Relationship owner mail address]
)

GL1 RO Onboarding Total Attended =
CALCULATE(
    DISTINCTCOUNT(
        'GL1 - RO Onboarding'[Relationship owner mail address]
    ),
    FILTER(
        'GL1 - RO Onboarding',
        'GL1 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Sep 3_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Dec 7_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Dec 9_Onboarding] = "Attended"
        || 'GL1 - RO Onboarding'[Dec 11_Onboarding] = "Attended"
    )
)


GL1 RO Onboarding Not Attended =
[GL1 RO Onboarding Total Invited]
- [GL1 RO Onboarding Total Attended]


GL1 RO Onboarding Completion Rate =
DIVIDE(
    [GL1 RO Onboarding Total Attended],
    [GL1 RO Onboarding Total Invited],
    0
)

GL1 RO Onboarding Remaining =
1 - [GL1 RO Onboarding Completion Rate]
