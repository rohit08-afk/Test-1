
=LET(
    EmptyRow,{"","","","","","","",""},
    PullData,LAMBDA(SheetName,GoLive,
        IFERROR(
            LET(
                Raw,INDIRECT("'"&SheetName&"'!A1:ZZ2000"),
                Headers,TAKE(Raw,1),
                Body,DROP(Raw,2),
                ValidRows,CHOOSECOLS(Body,1)<>"",
                Data,FILTER(Body,ValidRows),
                SessionCols,SEQUENCE(1,INT((COLUMNS(Raw)-3)/3),4,3),
                SessionHeaders,CHOOSECOLS(Headers,SessionCols),
                ActiveCols,FILTER(SessionCols,SessionHeaders<>""),
                RowCount,ROWS(Data),
                SessionCount,COLUMNS(ActiveCols),
                Seq,SEQUENCE(RowCount*SessionCount),
                RowIndex,MOD(Seq-1,RowCount)+1,
                ColIndex,INDEX(ActiveCols,1,INT((Seq-1)/RowCount)+1),
                HSTACK(
                    IF(Seq>0,GoLive,""),
                    INDEX(Data,RowIndex,1),
                    INDEX(Data,RowIndex,2),
                    INDEX(Data,RowIndex,3),
                    INDEX(Headers,1,ColIndex),
                    IFERROR(INDEX(Data,RowIndex,ColIndex)&"",""),
                    IFERROR(INDEX(Data,RowIndex,ColIndex+1)&"",""),
                    IFERROR(
                        IF(
                            INDEX(Data,RowIndex,ColIndex+2)="",
                            "",
                            INDEX(Data,RowIndex,ColIndex+2)
                        ),
                        ""
                    )
                )
            ),
            EmptyRow
        )
    ),
    Combined,VSTACK(
        {"Go Live","ExxonMobil Relationship Owner (RO)","Category Family","Persona","Session ID","Invited","Attended","Duration"},
        PullData("POs & PO Conversion","GL1"),
        PullData("Payables & Invoicing","GL1"),
        PullData("Fieldglass Services SES","GL1"),
        PullData("Professional Services SOW Ident","GL1"),
        PullData("POs & PO Conversion_GL2","GL2"),
        PullData("Payables & Invoicing_GL2","GL2"),
        PullData("Fieldglass Services SES_GL2","GL2"),
        PullData("Professional Services SOW_GL2","GL2")
    ),
    FILTER(Combined,CHOOSECOLS(Combined,1)<>"")
)
