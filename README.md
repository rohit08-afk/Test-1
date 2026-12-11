GL2 RO Onboarding Total Attended =
COALESCE(
    [GL2 RO Onboarding Dec 11],
    [GL2 RO Onboarding Dec 9],
    [GL2 RO Onboarding Dec 7],
    [GL2 RO Onboarding Baseline],
    0
)

GL2 RO Onboarding Not Attended =
[GL2 RO Onboarding Total Invited]
-
[GL2 RO Onboarding Total Attended]


GL2 RO Onboarding Completion Rate =
DIVIDE(
    [GL2 RO Onboarding Total Attended],
    [GL2 RO Onboarding Total Invited],
    0
)
