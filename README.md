let
    Raw = try Text.From([Vendor Number]) otherwise "",
    Parts = if Raw = null then {} else Text.Split(Raw, ","),
    Cleaned = List.Transform(
        Parts,
        (v) => Text.Upper(Text.Trim(v))
    ),
    Valid = List.Select(
        Cleaned,
        (v) => not List.Contains({"", "#N/A", "N/A"}, v)
    ),
    Normalised = List.Transform(
        Valid,
        (v) => if Text.Select(v, {"0".."9"}) = v
        then Text.PadStart(v, 10, "0")
        else v
    )
in
    if List.IsEmpty(Normalised) then null
    else Text.Combine(List.Distinct(Normalised), "|")
