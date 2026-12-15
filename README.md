GL2 Persona Master =
FILTER(
    DISTINCT(
        SELECTCOLUMNS(
            'GL2 - Supplier Persona Mapping',
            "Persona Display",
            'GL2 - Supplier Persona Mapping'[Persona Display]
        )
    ),
    NOT ISBLANK([Persona Display]) &&
    [Persona Display] <> ""
)
