# Events

## List of events

List all events. You can use the filter query parameter to fetch issues:

`GET /api/events`

**Parameters**

| Param  | Description  | Example |
|---|---|---|
| `q` | comparison expression.  | ?q=id>100|

**Response**

```json
[
    {
        "ID": 1016,
        "IDENT": "CREATED",
        "ENTITY": "org.century.scp.spocr.shop.models.domain.Shop",
        "TS": "2020-01-22T07:38:39.765+0000",
        "BODY": "{\"id\":999}"
    },
    {
        "ID": 1017,
        "IDENT": "CREATED",
        "ENTITY": "org.century.scp.spocr.shop.models.domain.Shop",
        "TS": "2020-01-22T07:38:39.767+0000",
        "BODY": "{\"id\":1000}"
    }
]
```