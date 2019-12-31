# Counterparties

## Get a single counterparty

**Request**

`GET /api/counterparties/:counterparty_id`

**Response**

```json
{
    "id": 1,
    "name": "Some kind of JName",
    "active": true,
    "version": 0
}
```

## List of counterparties

List all counterparties. You can use the filter query parameter to fetch issues:

`GET /api/counterparties`

**Parameters**

| Param  | Description  | Example |
|---|---|---|
| `q` | Search by part of name.  | ?q=manu|
| `active ` |  Sign that entity is active. Available values are `true/false/*`. Default value is `*`. | ?active=true |
| `page` | Page number | ?page=1 |
| `size` |  Page rows limit | ?size=100 |
| `sort` |  Sorting. Available values for the direction are `asc/desc`. | ?sort=id,asc |

**Response**

```json
{
    "content": [
        {
            "id": 1,
            "name": "Оптовый склад табак",
            "active": true,
            "version": 0
        },
        {
            "id": 2,
            "name": "Латариа",
            "active": true,
            "version": 0
        },
        {
            "id": 3,
            "name": "Пересортица",
            "active": true,
            "version": 0
        },
        {
            "id": 4,
            "name": "Недостача на складе (после ревизии)",
            "active": true,
            "version": 0
        },
        {
            "id": 5,
            "name": "Списание СКЛАДСКОЕ",
            "active": true,
            "version": 0
        }
    ],
    "pageable": {
        "sort": {
            "sorted": true,
            "unsorted": false,
            "empty": false
        },
        "offset": 0,
        "pageSize": 5,
        "pageNumber": 0,
        "unpaged": false,
        "paged": true
    },
    "totalPages": 200,
    "totalElements": 1000,
    "last": false,
    "size": 5,`
    "number": 0,
    "sort": {
        "sorted": true,
        "unsorted": false,
        "empty": false
    },
    "numberOfElements": 5,
    "first": true,
    "empty": false
}
```

## Edit an Counterparty

`PATCH /api/counterparties/:counterparty_id`

**Request**

```json
{
  "name": "New name",
  "active": "false",
  "version": 1
}
```