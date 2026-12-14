Supplier Session Attended =
CALCULATE(
    DISTINCTCOUNT('GL1 Webinar Measures'[Supplier Name]),
    'GL1 Webinar Measures'[Attendance Status] = "Attended"
)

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
