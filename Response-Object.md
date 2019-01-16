# SuccessResponse

You can be sure result succeed when `result = "success"`.

`data` field contains useful data returned from a called method.

```json
{
    "data": { ... },
    "result": "success"
}
```

# ErrorResponse

If `result = error` then something wrong. General error message is in `errorMessage` and stack trace or other details are in `errorDetails`.

```json
{
    "errorCode": "MISS_PARAM",
    "errorMessage": "Type parameter is empty (allowed: charinfo, charsave, charitem)",
    "errorDetails": "",
    "result": "error"
}
```