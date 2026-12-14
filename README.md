Supplier Invited Sessions =
VAR Sessions =
    CALCULATETABLE(
        SUMMARIZE(
            'GL1 Webinar Measures',
            'GL1 Webinar Measures'[Webinar Session],
            'GL1 Webinar Measures'[Webinar Date]
        ),
        'GL1 Webinar Measures'[Invited Status] = "Invited"
    )
RETURN
    CONCATENATEX(
        Sessions,
        'GL1 Webinar Measures'[Webinar Session],
        ", ",
        'GL1 Webinar Measures'[Webinar Date],
        ASC
    )
