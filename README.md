Review Status - Complete =
CALCULATE(
    [Total UNSPSC Rows],
    'UNSPSC - Working'[Review Status] = "Complete"
)


Review Status - Not Started =
CALCULATE(
    [Total UNSPSC Rows],
    'UNSPSC - Working'[Review Status] = "Not Started"
)


Review Status - Discussion Needed =
CALCULATE(
    [Total UNSPSC Rows],
    'UNSPSC - Working'[Review Status] = "Discussion Needed"
)


Review Status - Blank =
CALCULATE(
    [Total UNSPSC Rows],
    ISBLANK('UNSPSC - Working'[Review Status])
)


Review Status - Completion % =
DIVIDE(
    [Review Status - Complete],
    [Total UNSPSC Rows],
    0
)



EM Mapping - Agreed =
CALCULATE(
    [Total UNSPSC Rows],
    'UNSPSC - Working'[Agree with EM Category Mapping?] = "Yes"
)


EM Mapping - Not Agreed =
CALCULATE(
    [Total UNSPSC Rows],
    'UNSPSC - Working'[Agree with EM Category Mapping?] = "No"
)


EM Mapping - Blank =
CALCULATE(
    [Total UNSPSC Rows],
    ISBLANK('UNSPSC - Working'[Agree with EM Category Mapping?])
)



EM Mapping - Agreement % =
DIVIDE(
    [EM Mapping - Agreed],
    [EM Mapping - Agreed] + [EM Mapping - Not Agreed]
)



EM Mapping - Disagreement % =
DIVIDE(
    [EM Mapping - Not Agreed],
    [EM Mapping - Agreed] + [EM Mapping - Not Agreed]
)



