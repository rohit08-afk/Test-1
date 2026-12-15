GL2 CFM Master =
FILTER(
    DISTINCT(
        UNION(
            SELECTCOLUMNS(
                'GL2 - Supplier Integration Register',
                "CFM", TRIM('GL2 - Supplier Integration Register'[CFM])
            ),
            SELECTCOLUMNS(
                'GL2 - RO Attendance Mapping',
                "CFM", TRIM('GL2 - RO Attendance Mapping'[CFM])
            )
        )
    ),
    NOT ISBLANK([CFM]) &&
    [CFM] <> ""
)
