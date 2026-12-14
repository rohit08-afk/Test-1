Supplier Attended Sessions =
VAR Sessions =
    CALCULATETABLE(
        SUMMARIZE(
            'GL1 Webinar Measures',
            'GL1 Webinar Measures'[Webinar Session],
            'GL1 Webinar Measures'[Webinar Date]
        ),
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    )
RETURN
    CONCATENATEX(
        Sessions,
        'GL1 Webinar Measures'[Webinar Session],
        ", ",
        'GL1 Webinar Measures'[Webinar Date],
        ASC
    )


 Supplier Upcoming Sessions =
VAR Sessions =
    CALCULATETABLE(
        SUMMARIZE(
            'GL1 Webinar Measures',
            'GL1 Webinar Measures'[Webinar Session],
            'GL1 Webinar Measures'[Webinar Date]
        ),
        'GL1 Webinar Measures'[Invited Status] = "Invited",
        'GL1 Webinar Measures'[Webinar Date] >= TODAY()
    )
RETURN
    CONCATENATEX(
        Sessions,
        'GL1 Webinar Measures'[Webinar Session],
        ", ",
        'GL1 Webinar Measures'[Webinar Date],
        ASC
    )   
