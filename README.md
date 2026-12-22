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
