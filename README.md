GL1_Supplier_Count =
DISTINCTCOUNT (
    'GL1_Supplier_Validation'[Index]
)

GL1_Coverage_Pct =
DIVIDE (
    CALCULATE (
        [GL1_Supplier_Count],
        'GL1_Supplier_Validation'[Matching_Status]
            IN {"Available", "Partially Available"}
    ),
    [GL1_Supplier_Count],
    0
)
