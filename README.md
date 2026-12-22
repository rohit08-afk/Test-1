Kevin_Vendor_Lookup =
DISTINCT (
    SELECTCOLUMNS (
        FILTER (
            'LINE_ITEM_SPEND_DASHBOARD',
            NOT ISBLANK ( 'LINE_ITEM_SPEND_DASHBOARD'[VENDOR] )
        ),
        "Vendor_Number", 'LINE_ITEM_SPEND_DASHBOARD'[VENDOR],
        "Source_System", 'LINE_ITEM_SPEND_DASHBOARD'[SOURCE_SYSTEM],
        "Vendor_Name", 'LINE_ITEM_SPEND_DASHBOARD'[VENDOR_NAME],
        "Parent_Vendor", 'LINE_ITEM_SPEND_DASHBOARD'[PARENT_VENDOR]
    )
)

Vendor_Normalised =
VAR V =
    UPPER ( TRIM ( [Vendor_Number] & "" ) )
VAR IsNumeric =
    NOT ISBLANK ( IFERROR ( VALUE ( V ), BLANK () ) )
RETURN
    IF (
        V = "",
        BLANK (),
        IF (
            IsNumeric && LEN ( V ) < 10,
            REPT ( "0", 10 - LEN ( V ) ) & V,
            V
        )
    )
