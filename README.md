Supplier Upcoming Sessions =
VAR AlreadyAttended =
    CALCULATE(
        COUNTROWS('GL1 Webinar Measures'),
        'GL1 Webinar Measures'[Attendance Status] = "Attended"
    ) > 0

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
    IF(
        AlreadyAttended,
        BLANK(),
        CONCATENATEX(
            Sessions,
            'GL1 Webinar Measures'[Webinar Session],
            ", ",
            'GL1 Webinar Measures'[Webinar Date],
            ASC
        )
    )
