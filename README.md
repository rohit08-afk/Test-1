Matching_Status =
VAR V = 'GL2_Supplier_Validation'[Vendor Normalized]
VAR TotalVendors = PATHLENGTH ( V )
VAR MatchedVendors =
    COUNTROWS (
        FILTER (
            DISTINCT ( 'Kevin_Vendor_Lookup'[Vendor_Normalised] ),
            NOT ISBLANK ( 'Kevin_Vendor_Lookup'[Vendor_Normalised] )
                && PATHCONTAINS (
                    V,
                    'Kevin_Vendor_Lookup'[Vendor_Normalised]
                )
        )
    )
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( V ), "Missing Vendor Number",
        MatchedVendors = 0, "Not Available",
        MatchedVendors = TotalVendors, "Available",
        "Partially Available"
    )


    Source_System_Count =
VAR V = 'GL2_Supplier_Validation'[Vendor Normalized]
RETURN
    IF (
        ISBLANK ( V ),
        BLANK (),
        COALESCE (
            COUNTROWS (
                SUMMARIZE (
                    FILTER (
                        'Kevin_Vendor_Lookup',
                        NOT ISBLANK ( 'Kevin_Vendor_Lookup'[Source_System] )
                            && NOT ISBLANK ( 'Kevin_Vendor_Lookup'[Vendor_Normalised] )
                            && PATHCONTAINS (
                                V,
                                'Kevin_Vendor_Lookup'[Vendor_Normalised]
                            )
                    ),
                    'Kevin_Vendor_Lookup'[Source_System]
                )
            ),
            0
        )
    )


    GL2_Supplier_Count =
DISTINCTCOUNT (
    'GL2_Supplier_Validation'[Index]
)

