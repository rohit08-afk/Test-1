GL2 CFM Master =
FILTER(
    DISTINCT(
        UNION(
            SELECTCOLUMNS(
                'GL2 - Supplier Integration Register',
                "CFM",
                'GL2 - Supplier Integration Register'[CFM]
            ),
            SELECTCOLUMNS(
                'GL2 - RO Attendance Mapping',
                "CFM",
                'GL2 - RO Attendance Mapping'[CFM]
            )
        )
    ),
    NOT ISBLANK([CFM]) &&
    TRIM([CFM]) <> ""
)


= Table.SelectRows(
    #"Added Custom1",
    each [SAP Vendor Key] = null
    or Text.Trim(Text.From([SAP Vendor Key])) = ""
)
