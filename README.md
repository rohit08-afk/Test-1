GL1 Overlap Status =
IF(
    'GL2 - RO Onboarding'[Aug 7_Onboarding] = "Attended"
    || 'GL2 - RO Onboarding'[Aug 11_Onboarding] = "Attended"
    || 'GL2 - RO Onboarding'[Sep 3_Onboarding] = "Attended",
    "Overlap",
    "No Overlap"
)
