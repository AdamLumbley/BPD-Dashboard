# DAX Measures

I wrote Total Calls and Total Calls PY. Claude wrote the title banner, the YoY label, and the YoY % guardrails.

I specified the YoY guardrails: the value shows only when a single year is selected, and stays blank for the first year in the data.

## Total Calls

```dax
Total Calls = COUNTROWS(Calls)
```

## Total Calls PY

```dax
Total Calls PY =
CALCULATE([Total Calls], SAMEPERIODLASTYEAR('Date'[Date]))
```

## Total Calls YoY %

```dax
Total Calls YoY % =
VAR SelectedYear = SELECTEDVALUE ( 'Date'[Year] )
VAR FirstYear = YEAR ( CALCULATE ( MIN ( Calls[Response Date] ), REMOVEFILTERS () ) )
RETURN
    IF (
        HASONEVALUE ( 'Date'[Year] ) && SelectedYear > FirstYear,
        DIVIDE ( [Total Calls] - [Total Calls PY], [Total Calls PY] )
    )
```

## Total Calls YoY Label

```dax
Total Calls YoY Label =
VAR Change = [Total Calls YoY %]
RETURN
    IF (
        NOT ISBLANK ( Change ),
        IF ( Change > 0, "▲ ", IF ( Change < 0, "▼ " ) ) & FORMAT ( ABS ( Change ), "0.0%" )
    )
```

## Page Title & Date Banner

```dax
Page Title & Date Banner =
VAR ShowStart = MIN ( Calls[Response Date] )
VAR ShowEnd = MAX ( Calls[Response Date] )
VAR DateText =
    IF (
        ISBLANK ( ShowStart ),
        "No calls",
        FORMAT ( ShowStart, "mmm d, yyyy" ) & " – " & FORMAT ( ShowEnd, "mmm d, yyyy" )
    )
RETURN
    "Police Calls for Service: City of Boise Open Data | " & DateText
```
