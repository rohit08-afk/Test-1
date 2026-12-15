if [Relationship owner mail address] = null
    or Text.Trim([Relationship owner mail address]) = ""
then "Not Assigned"
else Text.Lower(Text.Trim([Relationship owner mail address]))
