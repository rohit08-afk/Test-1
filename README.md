= Table.NestedJoin(
    #"Expanded RO Priority",
    {"RO"},
    Table.SelectRows(
        #"GL1 - Supplier Integration Register",
        each [Master or Duplicate] <> "Duplicate"
    ),
    {"ExxonMobil Relationship Owner (RO)"},
    "Supplier Integration Register",
    JoinKind.LeftOuter
)
