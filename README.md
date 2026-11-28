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
    Original = if [Persona] = null
        then ""
        else Text.From([Persona]),
    Matched = List.Select(
        PersonaList,
        each Text.Contains(
            Original, _, Comparer.OrdinalIgnoreCase
        )
    ),
    Standardized = List.Transform(
        Matched,
        each if _ = "Contingent Labor"
        then "Beeline - Contingent Labor (/C)"
        else _
    )
in
    if List.IsEmpty(Standardized)
    then {null}
    else Standardized
