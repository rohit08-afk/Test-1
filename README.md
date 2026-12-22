let
    Raw = try Text.From([Vendor Number]) otherwise "",
    Parts = if Raw = null then {} else Text.Split(Raw, ","),
    Cleaned = List.Transform(
        Parts,
        each Text.Upper(Text.Trim(_))
    ),
    Valid = List.Select(
        Cleaned,
        each not List.Contains({"", "#N/A", "N/A"}, _)
    ),
    Normalised = List.Transform(
        Valid,
        each if Text.Select(_, {"0".."9"}) = _
        then Text.PadStart(_, 10, "0")
        else _
    )
in
    if List.IsEmpty(Normalised) then null
    else Text.Combine(List.Distinct(Normalised), "|")


    Matching_Status =
VAR V = 'GL1_Supplier_Validation'[Vendor Normalized]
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
VAR V = 'GL1_Supplier_Validation'[Vendor Normalized]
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
