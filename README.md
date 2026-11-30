GL1 CFM Master =
FILTER(
    DISTINCT(
        UNION(
            SELECTCOLUMNS(
                'GL1 - Supplier Integration Register',
                "CFM", 'GL1 - Supplier Integration Register'[CFM]
            ),
            SELECTCOLUMNS(
                'GL1 RO Attendance Mapping',
                "CFM", 'GL1 RO Attendance Mapping'[CFM]
            )
        )
    ),
    NOT ISBLANK([CFM]) &&
    TRIM([CFM]) <> ""
)
