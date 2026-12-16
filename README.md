= Table.AddColumn(
    #"Added Custom",
    "Session Date",
    each
        let
            DateText = Text.Trim(
                Text.AfterDelimiter([Session ID], "_")
            ),
            ParsedDate = try Date.FromText(
                DateText & " 2026",
                [Culture="en-US"]
            ) otherwise null,
            FinalDate =
                if ParsedDate = null then null
                else if Date.Month(ParsedDate) < 8
                then Date.AddYears(ParsedDate, 1)
                else ParsedDate
        in
            FinalDate,
    type date
)
