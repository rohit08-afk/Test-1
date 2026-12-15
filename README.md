Persona Display =
IF(
    ISBLANK('GL2 - Supplier Integration Register'[Persona])
        || TRIM('GL2 - Supplier Integration Register'[Persona]) = "",
    "Not Assigned***",
    'GL2 - Supplier Integration Register'[Persona]
)
