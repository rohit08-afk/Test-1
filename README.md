let
    PersonaList = {
        "Materials",
        "Services",
        "FI-to-PO",
        "Beeline - Consulting/MSP (/CS)",
        "Contingent Labor",
        "Logistics, T&L, Warehouse",
        "FI Invoice, No PO",
        "Beeline - Identity Creation",
        "Beeline - Contingent Labor (/C)",
        "LOBD & Trading"
    },

    Original =
        if [Persona] = null then ""
        else Text.From([Persona]),

    Matched = List.Select(
        PersonaList,
        each Text.Contains(
            Original,
            _,
            Comparer.OrdinalIgnoreCase
        )
    )

in
    if List.IsEmpty(Matched)
    then {"Not Assigned**"}
    else Matched
