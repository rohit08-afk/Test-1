Matching_Status =
VAR V = 'GL1_Supplier_Validation'[Vendor_Normalised]
VAR MatchCount =
    COUNTROWS (
        FILTER (
            'Kevin_Vendor_Lookup',
            'Kevin_Vendor_Lookup'[Vendor_Normalised] = V
        )
    )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( V ), "Missing Vendor Number",
        MatchCount > 0, "Available",
        "Not Available"
    )


    Source_System_Count =
VAR V = 'GL1_Supplier_Validation'[Vendor_Normalised]
RETURN
    IF (
        ISBLANK ( V ),
        BLANK (),
        COALESCE (
            CALCULATE (
                DISTINCTCOUNTNOBLANK (
                    'Kevin_Vendor_Lookup'[Source_System]
                ),
                FILTER (
                    'Kevin_Vendor_Lookup',
                    'Kevin_Vendor_Lookup'[Vendor_Normalised] = V
                )
            ),
            0
        )
    )
