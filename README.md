Vendor_Name_Validation =
VAR V = [Vendor Normalized]
VAR N = UPPER ( TRIM ( [Name] & "" ) )
VAR NameMatches =
    COUNTROWS (
        FILTER (
            'Kevin_Vendor_Lookup',
            NOT ISBLANK (
                'Kevin_Vendor_Lookup'[Vendor_Normalised]
            )
                && PATHCONTAINS (
                    V,
                    'Kevin_Vendor_Lookup'[Vendor_Normalised]
                )
                && (
                    UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Vendor_Name] ) ) = N
                    || UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Parent_Vendor] ) ) = N
                )
        )
    )
RETURN
    SWITCH (
        TRUE (),
        [Matching_Status] = "Missing Vendor Number", "Not Applicable",
        [Matching_Status] = "Not Available", "Not Applicable",
        N = "", "Missing Supplier Name",
        NameMatches > 0, "Name Matched",
        "Name Review Required"
    )


Alternative_Name_Match =
VAR N = UPPER ( TRIM ( [Name] & "" ) )
VAR NameMatches =
    COUNTROWS (
        FILTER (
            'Kevin_Vendor_Lookup',
            UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Vendor_Name] ) ) = N
                || UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Parent_Vendor] ) ) = N
        )
    )
RETURN
    SWITCH (
        TRUE (),
        [Matching_Status] IN {
            "Available", "Partially Available"
        }, "Not Applicable",
        N = "", "Missing Supplier Name",
        NameMatches > 0, "Potential Name Match",
        "No Name Match"
    )


    Vendor_Name_Validation =
VAR V = [Vendor Normalized]
VAR N = UPPER ( TRIM ( [Vendor_name] & "" ) )
VAR NameMatches =
    COUNTROWS (
        FILTER (
            'Kevin_Vendor_Lookup',
            NOT ISBLANK (
                'Kevin_Vendor_Lookup'[Vendor_Normalised]
            )
                && PATHCONTAINS (
                    V,
                    'Kevin_Vendor_Lookup'[Vendor_Normalised]
                )
                && (
                    UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Vendor_Name] ) ) = N
                    || UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Parent_Vendor] ) ) = N
                )
        )
    )
RETURN
    SWITCH (
        TRUE (),
        [Matching_Status] = "Missing Vendor Number", "Not Applicable",
        [Matching_Status] = "Not Available", "Not Applicable",
        N = "", "Missing Supplier Name",
        NameMatches > 0, "Name Matched",
        "Name Review Required"
    )



    Alternative_Name_Match =
VAR N = UPPER ( TRIM ( [Vendor_name] & "" ) )
VAR NameMatches =
    COUNTROWS (
        FILTER (
            'Kevin_Vendor_Lookup',
            UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Vendor_Name] ) ) = N
                || UPPER ( TRIM ( 'Kevin_Vendor_Lookup'[Parent_Vendor] ) ) = N
        )
    )
RETURN
    SWITCH (
        TRUE (),
        [Matching_Status] IN {
            "Available", "Partially Available"
        }, "Not Applicable",
        N = "", "Missing Supplier Name",
        NameMatches > 0, "Potential Name Match",
        "No Name Match"
    )

    
    
