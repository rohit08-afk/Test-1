let
    PersonaList = {
        "Materials",
        "Services",
        "FI-to-PO",
        "Beeline - Consulting/MSP (/CS)",
        "Logistics, T&L, Warehouse",
        "FI Invoice, No PO",
        "Beeline - Identity Creation",
        "LOBD & Trading",
        "Contingent Labor"
    },

    Original =
        if [Persona] = null
        then ""
        else Text.From([Persona]),

    WebinarType =
        if [Webinar Type] = null
        then ""
        else Text.Trim(Text.From([Webinar Type])),

    Matched =
        List.Select(
            PersonaList,
            each Text.Contains(
                Original, _,
                Comparer.OrdinalIgnoreCase
            )
        ),

    Standardized =
        List.Transform(
            Matched,
            each if _ = "Contingent Labor"
            then "Beeline - Contingent Labor (/C)"
            else _
        ),

    Eligible =
        List.Select(
            Standardized,
            each
                if WebinarType = "Materials" then
                    _ = "Materials"
                else if WebinarType = "Services" then
                    List.Contains(
                        {"Services", "Beeline - Identity Creation"},
                        _
                    )
                else if WebinarType = "Beeline" then
                    List.Contains(
                        {"Beeline - Consulting/MSP (/CS)",
                         "Beeline - Contingent Labor (/C)"},
                        _
                    )
                else false
        )
in
    Eligible
