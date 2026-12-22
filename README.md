let
    v = if [Vendor Number] = null then ""
        else Text.Upper(Text.Trim(Text.From([Vendor Number])))
in
    if v = "" then null
    else if Text.Select(v, {"0".."9"}) = v
    then Text.PadStart(v, 10, "0")
    else v
