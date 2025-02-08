Kudos to @werner-kapferer-lgs for this! [Source](https://github.com/Freika/dawarich/discussions/118#discussion-6923665)

The configuration of [GPSLogger](https://gpslogger.app/) is pretty simple and straightforward, so I want to share it with you:

- URL: `http://<your-dawarich-instance>/api/v1/owntracks/points?api_key=YOUR_API_KEY`
- HTTP Body:
    ```json
    {
        "_type" : "location",
        "t": "u",
        "acc": "%ACC",
        "alt": "%ALT",
        "batt": "%BATT",
        "bs": "%ISCHARGING",
        "lat": "%LAT",
        "lon": "%LON",
        "tst": "%TIMESTAMP",
        "vel": "%SPD_KPH"
    }
    ```

    If there is no `HTTP Body`, use `HTTP-Text` instead:

    HTTP-Text:
    ```text
    _type=location&t=u&acc=%ACC&alt=%ALT&batt=%BATT&bs=%ISCHARGING&lat=%LAT&lon=%LON&tst=%TIMESTAMP&vel=%SPD_KPH
    ```

- HTTP-Headers:
    ```
    Content-Type: application/json
    ```
- HTTP-Method: `POST`